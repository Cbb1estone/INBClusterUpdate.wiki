
# Instalación y Configuración de GlusterFS en el Clúster

> **Nota:** Todos los nodos deben configurarse de manera similar.  
> Las IPs privadas mencionadas corresponden a cada nodo del clúster.  
> Para ver la IP privada de un nodo, puedes usar el comando:
```bash
ip a | grep inet
# o
hostname -I
```
Busca una IP en el rango de tu red local, por ejemplo `172.24.220.x`.

---

## 1. Instalación de GlusterFS

Instala los paquetes necesarios en **cada nodo del clúster**:

```bash
sudo apt install glusterfs-cli glusterfs-client glusterfs-common glusterfs-server
```

---

## 2. Iniciar y habilitar el servicio GlusterFS

Activa el servicio para que arranque automáticamente en cada nodo:

```bash
sudo systemctl start glusterd
sudo systemctl enable glusterd
```

---

## 3. Configuración de `/etc/hosts`

Edita el archivo `/etc/hosts` en **cada nodo** para que se reconozcan entre sí por nombre:

```bash
sudo vi /etc/hosts
```

Agrega las IPs privadas reales de tus nodos:

```
172.24.220.X hahn      # IP privada del nodo Hahn
172.24.220.Y nyquist   # IP privada del nodo Nyquist
# 172.24.220.Z <nombre_futuro> # IP privada de futuros nodos
```

Verifica conectividad entre nodos:

```bash
ping hahn
ping nyquist
```

---

## 4. Verificar instalación de GlusterFS

```bash
dpkg -l | grep glusterfs
```

---

## 5. Comprobación de conexión entre nodos (Peer)

Desde uno de los nodos (por ejemplo, `hahn`):

```bash
sudo gluster peer probe nyquist
```

Verifica el estado de los peers:

```bash
sudo gluster peer status
```

Ver el estado del servicio:

```bash
sudo systemctl status glusterd
```

---

## 6. Crear carpeta para almacenamiento

En **cada nodo**, crea la carpeta donde GlusterFS almacenará los datos (brick):

```bash
sudo mkdir -p /mnt/glustertmp/homevol
```

---

## 7. Crear el volumen GlusterFS para `/home`

Desde uno de los nodos (por ejemplo `hahn`):

```bash
sudo gluster volume create homevol replica 2 hahn:/mnt/glustertmp/homevol nyquist:/mnt/glustertmp/homevol force
```

**Explicación:**
- `replica 2`: Los datos se replican en los dos nodos iniciales.
- Los nombres de los nodos (`hahn`, `nyquist`) deben estar definidos en `/etc/hosts`.
- `force`: Permite la creación incluso si las carpetas no están vacías (usar con precaución).

---

## 8. Iniciar el volumen

```bash
sudo gluster volume start homevol
sudo gluster volume status
```

---

## 9. Crear punto de montaje en cliente

```bash
sudo mkdir -p /mnt/glusterfs_home
```

---

## 10. Montar el volumen

```bash
sudo mount -t glusterfs hahn:/homevol /mnt/glusterfs_home
```

> Puedes usar el nombre de cualquier nodo que esté en la réplica (`hahn` o `nyquist`).

---

## EXTRA: Migrar `/home` a GlusterFS

Desde `hahn`, mueve los datos actuales de `/home` al nuevo volumen:

```bash
sudo mkdir -p /mnt/glusterfs_home
sudo mount -t glusterfs hahn:/homevol /mnt/glusterfs_home
sudo rsync -av /home/ /mnt/glusterfs_home/
```

### Montar el volumen en `/home` (permanente)

Agrega al archivo `/etc/fstab`:

```bash
echo 'hahn:/homevol /home glusterfs defaults,_netdev 0 0' | sudo tee -a /etc/fstab
```

Si `/home` ya está montado, desmóntalo (haz backup antes si es producción):

```bash
sudo umount /home
```

Montar todos los volúmenes definidos en `/etc/fstab`:

```bash
sudo mount -a
```

Verifica que `/home` esté montado desde GlusterFS:

```bash
df -h | grep home
```

---

## Pruebas de funcionamiento

Desde cualquier nodo del clúster:

```bash
sudo touch /home/testfile_gluster
ls -l /home/
```

> Este archivo debe ser visible y accesible desde todos los nodos.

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

> Verifica que el archivo `prueba_usuario.txt` aparezca en los otros nodos.

---

## Consideraciones para el crecimiento del clúster

### 1. Preparación de los nuevos nodos

- **Instalación y servicios**:  
Instala GlusterFS y habilita el servicio en cada nuevo nodo (ver pasos 1 y 2).

- **Configuración de `/etc/hosts`**:  
Asegúrate de que **todos** los nodos (nuevos y existentes) se reconozcan por nombre.

- **Crear carpeta para almacenamiento**:  
```bash
sudo mkdir -p /mnt/glustertmp/homevol
```

---

### 2. Expansión del clúster (Peer Probe)

Desde un nodo existente (por ejemplo, `hahn`):

```bash
sudo gluster peer probe <nombre_del_nuevo_nodo>
sudo gluster peer status
```

---

### 3. Escalado del volumen (Add-Brick)

Agrega los nuevos bricks al volumen existente:

```bash
sudo gluster volume add-brick homevol replica <numero_total_de_replicas> <nuevo_nodo_1>:/mnt/glustertmp/homevol <nuevo_nodo_2>:/mnt/glustertmp/homevol force
```

**Ejemplo**: Para pasar de 2 a 3 réplicas con un nodo `fourier`:

```bash
sudo gluster volume add-brick homevol replica 3 hahn:/mnt/glustertmp/homevol nyquist:/mnt/glustertmp/homevol fourier:/mnt/glustertmp/homevol force
```

> Ajusta `numero_total_de_replicas` según los bricks y la política de redundancia deseada.  
> Verifica estado del volumen tras añadir bricks:

```bash
sudo gluster volume status
sudo gluster volume info
```

---

### 4. Montaje en los nuevos clientes

Si los nuevos equipos también serán clientes del volumen `/home`, crea el punto de montaje y configura `/etc/fstab` como en los nodos iniciales.
