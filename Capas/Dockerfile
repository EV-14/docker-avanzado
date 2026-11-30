# Capa 1: La imagen base
FROM ubuntu:24.04

# Capa 2: Ejecuta update, instalada curl y borra lista de paquetes descargada
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Capa 3: Copia el contenido del directorio actual al directorio /app de la imagen
WORKDIR /app
COPY . .

# Capa 4: Ejecuta un comando de terminal
CMD ["echo", "Hello World"]