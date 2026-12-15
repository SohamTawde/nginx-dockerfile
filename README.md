# Nginx Docker demo

Serve a static login page locally with Nginx in an Ubuntu container. The page demonstrates the layout only. It has no authentication backend, so use dummy data.

## Run locally

Start Docker and run these commands from the folder containing the Dockerfile.

```sh
docker build -t nginx-login-demo .
docker run --rm -p 127.0.0.1:8080:80 nginx-login-demo
```

Open [http://127.0.0.1:8080](http://127.0.0.1:8080) in your browser. You should see **Login Page** with the styles from [style.css](style.css).

Press **Ctrl+C** in the terminal to stop the container. Docker removes the stopped container automatically.

## Make changes

Edit [index.html](index.html) or [style.css](style.css), then rebuild and rerun the image using the commands above. The [Dockerfile](Dockerfile) copies the build context into `/var/www/html/` at build time, so keep private files out of that directory and the build context.

If port 8080 is busy, use `-p 127.0.0.1:8081:80` and open [http://127.0.0.1:8081](http://127.0.0.1:8081).
