# Dashy + Glances Dashboard

This project provides a simple, single-pane-of-glass dashboard using [Dashy](https://dashy.to/) and [Glances](https://nicolargo.github.io/glances/).

## Installation

### Standard Docker / Docker Compose

1. **Prerequisites**: Ensure you have Docker and Docker Compose installed.
2. **Deploy**:
   ```bash
   docker-compose up -d
   ```
3. **Access**:
   - Dashy: [http://localhost:8080](http://localhost:8080)
   - Glances (direct): [http://localhost:61208](http://localhost:61208)

### Podman Rootless (Ubuntu)

This setup is fully compatible with rootless Podman.

1. **Prerequisites**: Ensure `podman` and `podman-compose` are installed.
2. **Deploy**:
   ```bash
   podman-compose up -d
   ```
   *Note: If `podman-compose` is not available, you can use `podman compose` if you have the compose plugin installed.*

3. **Container Monitoring (Optional)**:
   To allow Glances to monitor your rootless Podman containers, you need to expose the Podman socket and mount it.
   - Enable the user socket:
     ```bash
     systemctl --user enable --now podman.socket
     ```
   - Update `docker-compose.yml` to mount the socket (replace the commented-out volumes section):
     ```yaml
     volumes:
       - ${XDG_RUNTIME_DIR}/podman/podman.sock:/var/run/docker.sock:ro
     ```

4. **Permissions**:
   Both Dashy and Glances run as your current user and do not require root privileges. Glances can monitor most host stats rootless, though some hardware-specific info might be restricted by the kernel.

### Configuration Notes
- **Communication**: The `conf.yml` file is mapped to Dashy. It uses Dashy's internal proxy (`useProxy: true`) to communicate with the Glances container via its service name (`http://glances:61208`), avoiding CORS issues and simplifying networking.
- **Widget Setup**: The Glances widgets in `conf.yml` (`gl-cpu-usage`, `gl-mem-usage`, `gl-load-average`) are configured to use the internal container URL.
- **Host Stats**: Glances is configured with `pid: host` to allow it to monitor the host system's processes.
- **Customization**: You can add more widgets to `conf.yml`. Dashy supports a wide range of Glances-specific widgets like `gl-disk-space`, `gl-network-traffic`, and more. See [Dashy Documentation](https://dashy.to/docs/widgets) for the full list.
