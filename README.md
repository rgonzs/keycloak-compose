# Keycloak

- [Generar certificados](#generar-certificados)
  - [CA](#ca)
  - [Servidor](#servidor)

## Generar certificados

### CA

Generar llave privada

```shell
openssl genrsa -out ca.key 4096
```

Generar certificado CA

```shell
openssl req -x509 -new -nodes -key ca.key -subj "/CN=LABS-CA" -days 10000 -out ca.crt
```

### Servidor

Generar llave privada

```shell
openssl genrsa -out keycloak.key 2048
```

Crear una solicitud de certificado usando el archivo de configuracion `keycloak-csr.conf`

```shell
openssl req -new -key keycloak.key -out keycloak.csr -config keycloak-csr.conf
```

Generar el certificado usando el CSR y la CA.

```shell
openssl x509 -req -in keycloak.csr -CA ca.crt -CAkey ca.key \
    -CAcreateserial -out keycloak.crt -days 365 \
    -extensions v3_ext -extfile keycloak-csr.conf -sha256
```
