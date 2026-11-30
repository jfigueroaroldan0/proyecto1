# Informe de pruebas

Todas las órdenes se lanzan en mi equipo, desde el directorio `ansible/` del repositorio, con el
escenario ya desplegado (`tofu apply` y `ansible-playbook site.yaml`).

Antes de empezar guardo en `B` la IP del balanceador en la red NAT, que es la que da DHCP:

```bash
B=$(virsh domifaddr balanceador | awk '/ipv4/ {split($4,a,"/"); print a[1]}'); echo $B
```

* Resultado esperado: una IP de la red `192.168.210.0/24`.

## Modificación 1: Balanceo con HAProxy

Qué demuestra: la aplicación la sirven dos servidores web (`web1` y `web2`) detrás de HAProxy,
que reparte las peticiones entre ellos, y la aplicación sigue funcionando aunque se caiga uno.

### 1.1. HAProxy reparte las peticiones entre web1 y web2

* Dónde: en mi equipo.
* Orden:

  ```bash
  for i in 1 2 3 4; do curl -s -o /dev/null -D - http://$B/ | grep -i "SERVERID"; done
  ```

* Resultado esperado: cada petición nueva (sin cookie) la atiende un backend distinto, así que la
  cookie que pone HAProxy va alternando entre los dos:

  ```
  set-cookie: SERVERID=web1; path=/
  set-cookie: SERVERID=web2; path=/
  set-cookie: SERVERID=web1; path=/
  set-cookie: SERVERID=web2; path=/
  ```

  (Puede empezar por `web2`; lo que importa es que se alternan).

### 1.2. Si se cae web2, la aplicación sigue funcionando

* Dónde: en mi equipo.
* Orden:

  ```bash
  ansible web2 -b -m ansible.builtin.service -a "name=apache2 state=stopped"
  sleep 8
  curl -s "http://$B:8404/;csv" | grep -E "^webservers,web[12]," | cut -d, -f1,2,18
  for i in 1 2 3 4; do curl -s -o /dev/null -D - http://$B/ | grep -iE "^HTTP|SERVERID"; done
  ansible web2 -b -m ansible.builtin.service -a "name=apache2 state=started"
  ```

  (El `sleep 8` es el tiempo que tarda HAProxy en dar por caído un backend: 3 comprobaciones
  fallidas cada 2 segundos).

* Resultado esperado: HAProxy marca `web2` como caído y deja `web1` en servicio:

  ```
  webservers,web1,UP
  webservers,web2,DOWN
  ```

  Las cuatro peticiones responden `HTTP/1.1 200 OK` con `set-cookie: SERVERID=web1; path=/`;
  ninguna es un `503`. La última orden vuelve a arrancar Apache en `web2`.

## Modificación 2: Almacenamiento compartido con NFS

Qué demuestra: los dos servidores web no tienen una copia propia de la aplicación, sino que montan
por NFS el DocumentRoot que exporta `almacen`, así que lo que hay en `almacen` lo sirven los dos.

### 2.1. web1 y web2 montan el DocumentRoot por NFS desde almacen

* Dónde: en mi equipo.
* Orden:

  ```bash
  ansible servidores_web -m ansible.builtin.setup -a "filter=ansible_mounts"
  ```

* Resultado esperado: en `web1` y en `web2`, entre los puntos de montaje aparece el DocumentRoot
  como el mismo recurso NFS de `almacen` (10.0.0.40), montado en solo lectura:

  ```
  "device": "10.0.0.40:/var/www/guestbook",
  "fstype": "nfs4",
  "mount": "/var/www/guestbook",
  "options": "ro,...
  ```

### 2.2. Un fichero que solo se crea en almacen lo sirven web1 y web2

* Dónde: en mi equipo.
* Orden:

  ```bash
  ansible almacen -b -m ansible.builtin.copy -a "content='Fichero servido desde almacen por NFS' dest=/var/www/guestbook/prueba-nfs.txt"
  curl -s -b SERVERID=web1 http://$B/prueba-nfs.txt; echo
  curl -s -b SERVERID=web2 http://$B/prueba-nfs.txt; echo
  ```

* Resultado esperado: el fichero solo se crea en `almacen`, sin tocar los servidores web. Al
  pedirlo forzando cada backend con la cookie de HAProxy, los dos devuelven el mismo contenido:

  ```
  Fichero servido desde almacen por NFS
  Fichero servido desde almacen por NFS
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
  ansible balanceador -b --check -m ansible.posix.sysctl -a "name=net.ipv4.ip_forward value=1 sysctl_set=true"
  ansible balanceador -b --check -m ansible.builtin.iptables -a "table=nat chain=POSTROUTING source=10.0.0.0/24 out_interface=ens3 jump=MASQUERADE"
  ```

  (Con `--check` no se cambia nada: el módulo solo dice si tendría que cambiar algo).

* Resultado esperado: en la red NAT solo hay una concesión, la del `balanceador` (con la IP de
  `$B`); ninguna de `web1`, `web2`, `almacen` ni `bd`. Las dos órdenes de Ansible terminan en
  `balanceador | SUCCESS` con `"changed": false`: el reenvío ya está activado y la regla de SNAT
  de la red de datos ya existe (si faltara alguno, saldría `CHANGED`).

### 3.2. Las máquinas aisladas salen a Internet a través del balanceador

* Dónde: en mi equipo.
* Orden:

  ```bash
  ansible web1:almacen:bd -m ansible.builtin.setup -a "filter=ansible_default_ipv4"
  ansible web1:almacen:bd -m ansible.builtin.uri -a "url=http://deb.debian.org/debian/"
  ```

* Resultado esperado: en las tres máquinas la puerta de enlace es el balanceador
  (`"gateway": "10.0.0.30"`), y desde ellas se descarga una página de Internet: la segunda orden
  termina en `SUCCESS` con `"status": 200`.
