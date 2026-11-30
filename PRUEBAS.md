# Informe de pruebas

Todas las órdenes se lanzan en mi equipo, desde el directorio `ansible/` del repositorio, con el
escenario ya desplegado (`tofu apply` y `ansible-playbook site.yaml`).

Antes de empezar miro la IP del balanceador en la red NAT y la guardo en `B`:

```bash
virsh domifaddr balanceador
B=192.168.210.X
```

(`192.168.210.X` es la IP que sale en la primera orden).

## Modificación 1: Balanceo con HAProxy

Qué demuestra: la aplicación la sirven dos servidores web (`web1` y `web2`) detrás de HAProxy,
que reparte las peticiones entre ellos, y la aplicación sigue funcionando aunque se caiga uno.

### 1.1. HAProxy reparte las peticiones entre web1 y web2

* Dónde: en mi equipo.
* Orden:

  ```bash
  for i in 1 2 3 4; do curl -sI http://$B | grep -i serverid; done
  ```

* Resultado esperado: la cookie que pone HAProxy va alternando entre los dos servidores web
  (puede empezar por `web2`):

  ```
  set-cookie: SERVERID=web1; path=/
  set-cookie: SERVERID=web2; path=/
  set-cookie: SERVERID=web1; path=/
  set-cookie: SERVERID=web2; path=/
  ```

### 1.2. Si se cae web2, la aplicación sigue funcionando

* Dónde: en mi equipo.
* Orden:

  ```bash
  ansible web2 -b -m service -a "name=apache2 state=stopped" | grep CHANGED
  sleep 8
  for i in 1 2 3 4; do curl -sI http://$B | grep -iE "^HTTP|serverid"; done
  ansible web2 -b -m service -a "name=apache2 state=started" | grep CHANGED
  ```

  (El `sleep 8` es lo que tarda HAProxy en dar por caído un servidor web).

* Resultado esperado: las cuatro peticiones responden bien y todas las atiende `web1`; ninguna
  es un `503`:

  ```
  web2 | CHANGED => {
  HTTP/1.1 200 OK
  set-cookie: SERVERID=web1; path=/
  HTTP/1.1 200 OK
  set-cookie: SERVERID=web1; path=/
  HTTP/1.1 200 OK
  set-cookie: SERVERID=web1; path=/
  HTTP/1.1 200 OK
  set-cookie: SERVERID=web1; path=/
  web2 | CHANGED => {
  ```

## Modificación 2: Almacenamiento compartido con NFS

Qué demuestra: los dos servidores web no tienen una copia propia de la aplicación, sino que montan
por NFS el DocumentRoot que exporta `almacen`, así que lo que hay en `almacen` lo sirven los dos.

### 2.1. web1 y web2 montan el DocumentRoot por NFS desde almacen

* Dónde: en mi equipo.
* Orden:

  ```bash
  ansible servidores_web -m setup -a "filter=ansible_mounts" | grep -E "SUCCESS|device.*10.0.0.40"
  ```

* Resultado esperado: los dos servidores web tienen montado el recurso NFS de `almacen`
  (10.0.0.40); pueden salir en cualquier orden:

  ```
  web1 | SUCCESS => {
                  "device": "10.0.0.40:/var/www/guestbook",
  web2 | SUCCESS => {
                  "device": "10.0.0.40:/var/www/guestbook",
  ```

### 2.2. Un fichero que solo se crea en almacen lo sirven web1 y web2

* Dónde: en mi equipo.
* Orden:

  ```bash
  ansible almacen -b -m copy -a "content='hola desde almacen' dest=/var/www/guestbook/nfs.txt" | grep CHANGED
  curl -s -b SERVERID=web1 http://$B/nfs.txt; echo
  curl -s -b SERVERID=web2 http://$B/nfs.txt; echo
  ```

* Resultado esperado: el fichero solo se crea en `almacen`, pero al pedirlo a cada servidor web
  (con la cookie de HAProxy) los dos devuelven lo mismo:

  ```
  almacen | CHANGED => {
  hola desde almacen
  hola desde almacen
  ```

## Modificación 3: Red muy aislada con el balanceador de router (SNAT)

Qué demuestra: `web1`, `web2`, `almacen` y `bd` ya no tienen interfaz en la red NAT, así que
desde fuera solo se llega al balanceador; aun así salen a Internet porque el balanceador les hace
de router con SNAT.

### 3.1. Solo el balanceador está en la red NAT y hace SNAT de la red de datos

* Dónde: en mi equipo.
* Orden:

  ```bash
  virsh net-dhcp-leases p1-red-nat
  ansible balanceador -b --check -m sysctl -a "name=net.ipv4.ip_forward value=1 sysctl_set=true" | grep SUCCESS
  ansible balanceador -b --check -m iptables -a "table=nat chain=POSTROUTING source=10.0.0.0/24 out_interface=ens3 jump=MASQUERADE" | grep SUCCESS
  ```

  (Con `--check` no se cambia nada: Ansible solo dice si tendría que cambiar algo).

* Resultado esperado: en la red NAT solo hay una concesión, la del `balanceador`. Las dos órdenes
  de Ansible dan `SUCCESS` (no `CHANGED`), porque el reenvío ya está activado y la regla de SNAT
  ya existe:

  ```
   Expiry Time           dirección MAC       Protocol   IP address           Hostname      ...
  -------------------------------------------------------------------------------------------
   ...                   ...                 ipv4       192.168.210.X/24     balanceador   ...

  balanceador | SUCCESS => {
  balanceador | SUCCESS => {
  ```

### 3.2. Las máquinas aisladas salen a Internet a través del balanceador

* Dónde: en mi equipo.
* Orden:

  ```bash
  ansible web1:almacen:bd -m setup -a "filter=ansible_default_ipv4" | grep gateway
  ansible web1:almacen:bd -m uri -a "url=http://deb.debian.org/debian/" | grep '"status"'
  ```

* Resultado esperado: las tres máquinas tienen como puerta de enlace el balanceador y descargan
  una página de Internet:

  ```
            "gateway": "10.0.0.30",
            "gateway": "10.0.0.30",
            "gateway": "10.0.0.30",
      "status": 200,
      "status": 200,
      "status": 200,
  ```
