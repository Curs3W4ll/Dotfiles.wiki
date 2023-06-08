# Docker

## Make Docker commands runnable without sudo

<details>
<summary>Linux</summary>

Create the Docker group:
```bash
sudo groupadd docker
```

Add user to Docker group:
```bash
sudo usermod -aG docker $USER
```

Reload group:
```bash
newgrp docker
```

Start Docker if it's not already running:
```bash
sudo systemctl start docker
```

Test if it works:
```bash
docker run hello-world
```

</details>
