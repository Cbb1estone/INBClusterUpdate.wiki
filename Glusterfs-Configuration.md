# Instalación y Configuración de GlusterFS en el Clúster

> **Nota:** Todos los nodos deben configurarse de manera similar. Las IPs privadas mencionadas corresponden a cada nodo del clúster.
> Para ver la IP privada de un nodo, puedes usar el comando:
> `ip a | grep inet` o `hostname -I`
> Busca una IP en el rango de tu red local, por ejemplo `172.24.220.x`.

## 1. Instalación de GlusterFS

Instalar los paquetes necesarios en **cada nodo del clúster**:

```bash
sudo apt install glusterfs-cli glusterfs-client glusterfs-common glusterfs-server
```

---

## 2. Iniciar y habilitar el servicio GlusterFS

Activar el servicio para que arranque automáticamente en cada nodo:

```bash
sudo systemctl start glusterd
sudo systemctl enable glusterd
```

---

## 3. Configuración de /etc/hosts

Edita el archivo `/etc/hosts` en cada nodo para que se reconozcan entre sí por nombre:

```bash
sudo vi /etc/hosts
```

Agrega las IPs privadas reales de tus nodos:

```
172.24.220.121 hahn     # IP privada del nodo Hahn
172.24.220.126 nyquist  # IP privada del nodo Nyquist
172.24.220.124 Fourier  # IP privada del nodo Fourier 
```

Puedes verificar conectividad entre nodos con:
```bash
ping hahn
ping nyquist
ping demian
```

---

## 4. Verificar instalación de GlusterFS

```bash
dpkg -l | grep glusterfs
```

---

## 5. Comprobación de conexión entre nodos (Peer)

Desde uno de los nodos (por ejemplo, `hahn`), agregar los otros nodos al clúster:

```bash
sudo gluster peer probe nyquist
sudo gluster peer probe demian
```

Verificar estado de los peers:

```bash
sudo gluster peer status
```

Ver estado del servicio:

```bash
sudo systemctl status glusterd
```

---

## 6. Crear carpeta para almacenamiento

En **cada nodo**, crear la carpeta donde GlusterFS almacenará los datos:

```bash
sudo mkdir -p /glusterfs/homevol
```

---

## 7. Crear el volumen GlusterFS para /home

Desde uno de los nodos (por ejemplo `hahn`), crear el volumen:

```bash
sudo gluster volume create homevol replica 3 transport tcp hahn:/glusterfs/homevol nyquist:/glusterfs/homevol demian:/glusterfs/homevol force
```

Explicación:
- `replica 3`: Todos los datos se replican en los tres nodos.
- `transport tcp`: Comunicación vía TCP.
- Los nombres deben estar definidos en `/etc/hosts`.

---

## 8. Iniciar el volumen

```bash
sudo gluster volume start homevol
```

Verificar estado:

```bash
sudo gluster volume status
```

---
## 9. Crear punto de montaje en cliente
```bash
sudo mkdir -p /mnt/glusterfs_home
```
## 10. Montar el volumen 
```bash
sudo mount -t glusterfs hahn:homevol /mnt/glusterfs_home
```
_Se puede poner tanto hahn, nyquist o fourier (Cualquiera que este en la replica)_
## EXTRA. Migrar /home a GlusterFS

Desde `hahn`, mover los datos actuales de `/home` al nuevo volumen:

```bash
sudo mkdir -p /mnt/glusterfs_home
sudo mount -t glusterfs hahn:/homevol /mnt/glusterfs_home
sudo rsync -av /home/ /mnt/glusterfs_home/
```

---

## Montar el volumen en /home

En todos los nodos:

1. Agregar al archivo `/etc/fstab`:

```bash
echo 'hahn:/homevol /home glusterfs defaults,_netdev 0 0' | sudo tee -a /etc/fstab
```

2. Desmontar `/home` si es necesario (¡haz backup antes!):
```bash
sudo umount /home
```

3. Montar el volumen:
```bash
sudo mount -a
```

Verifica:
```bash
df -h | grep home
```

---

## Pruebas de funcionamiento

Desde cualquier nodo:

```bash
sudo touch /home/testfile_gluster
ls -l /home/
```

Debe verse en todos los nodos.

---

## Información del volumen

```bash
sudo gluster volume info
```

---

## Verificación general

- Ver peers del clúster:

```bash
sudo gluster peer status
```

- Ver estado del volumen:

```bash
sudo gluster volume status
```

- Verificar montaje:

```bash
df -h | grep gluster
```

- Validar replicación:

```bash
sudo touch /home/prueba_usuario.txt
ls -l /home/
```

Y verificarlo en los otros nodos.

---
