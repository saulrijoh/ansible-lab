# Laboratorio de Docker y Ansible

## Objetivo

Crear dos servidores Ubuntu en contenedores Docker y administrarlos con Ansible para consultar su información y configurar archivos y directorios.

## Requisitos

- Docker en ejecución y Docker Compose.
- Ansible instalado en la máquina anfitriona.
- Colección `community.docker` para la conexión con los contenedores:

  ```bash
  ansible-galaxy collection install community.docker
  ```

## Iniciar y preparar los contenedores

Desde esta carpeta, ejecutar:

```bash
docker compose up -d
docker ps
```

Instalar Python en ambos contenedores antes de utilizar Ansible:

```bash
docker exec server1 bash -c 'apt update && apt install -y python3'
docker exec server2 bash -c 'apt update && apt install -y python3'
```

Si los contenedores se eliminan y recrean, es necesario volver a instalar Python. No se necesita SSH: Ansible utiliza el cliente Docker para conectarse.

## Comprobar la conexión y ejecutar el playbook

```bash
ansible docker -i inventory.ini -m ping
ansible-playbook -i inventory.ini playbook.yml
```

El playbook muestra los datos de los servidores y crea `/tmp/ansible-demo/info.txt` y los directorios `logs`, `backup` y `config` en cada contenedor. Para verificar el resultado:

```bash
docker exec server1 cat /tmp/ansible-demo/info.txt
docker exec server1 ls -l /tmp/ansible-demo
docker exec server2 cat /tmp/ansible-demo/info.txt
docker exec server2 ls -l /tmp/ansible-demo
```

## Captura de la ejecución

Pendiente: agregar aquí una captura del resultado exitoso del playbook, incluyendo el resumen de ambos servidores, antes de entregar el repositorio.

## Detener el laboratorio

```bash
docker compose down
```

Este comando elimina los contenedores y su contenido; será necesario prepararlos de nuevo para otra ejecución.
