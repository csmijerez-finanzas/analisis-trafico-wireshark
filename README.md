# Reporte de Análisis de Tráfico

Checkpoint: Análisis de tráfico e identificación de protocolos inseguros.

**Reporte completo en PDF:** [Reporte_Trafico_Jerez_Camila.pdf](Reporte_Trafico_Jerez_Camila.pdf)

## 1. Introducción

Capturé con Wireshark el tráfico de mi laboratorio, una máquina virtual con Ubuntu en mi computadora, mientras visitaba `http://neverssl.com` y `https://www.wikipedia.org`. El objetivo es identificar los protocolos, distinguir los seguros de los inseguros y ver qué información queda expuesta. La captura tiene 1015 paquetes.

## 2. Inventario de protocolos

| Protocolo | Para qué sirve | Paquetes | Seguridad |
|---|---|---|---|
| DNS | Traduce nombres de sitios a direcciones IP. | 54 | Inseguro: viaja sin cifrar |
| TCP | Establece y ordena las conexiones. | 924 | No cifra por sí mismo |
| HTTP | Transporta páginas web. | 14 | Inseguro: texto plano |
| TLS | Cifra la comunicación de HTTPS. | 350 | Seguro |
| QUIC | Transporte cifrado que usa HTTP/3. | 23 | Seguro |
| ICMPv6 | Avisa errores de la red IPv6. | 14 | No cifra; es de control |

HTTP y la mayor parte de TLS viajan dentro de TCP, por eso los números se superponen.

## 3. Análisis DNS

- **Dominio resuelto:** neverssl.com
- **Dirección IP obtenida:** 100.20.100.155

También resolvió www.wikipedia.org, con la dirección 195.200.68.224. Como DNS viaja sin cifrar, quien vea la red sabe qué sitios visito.

![Filtro dns: el paquete 392 trae la dirección de neverssl.com](capturas/01_dns.png)

## 4. Tráfico HTTP

| Dato | Valor |
|---|---|
| Método | GET |
| Host | neverssl.com |
| URI solicitada | / |
| Código de respuesta | 200 OK |

Pedido en el paquete 401 y respuesta en el 415. Los pedidos a otras direcciones los hizo Firefox solo.

![Filtro http](capturas/02_http.png)

**Fuga de datos en texto plano:** al seguir la conversación se lee todo: el sitio, mi navegador, mi sistema operativo, mi idioma y el código completo de la página.

![Contenido HTTP legible, sin ningún cifrado](capturas/03_http_texto_plano.png)

## 5. Tráfico HTTPS

**Diferencias con HTTP:** en HTTP se ven el pedido y la página. En HTTPS solo aparece «Application Data», es decir, datos cifrados con TLS 1.3.

**¿Se puede leer la página?** No. Solo se ven las direcciones IP, la cantidad de datos y el nombre del sitio, www.wikipedia.org, que se envía al iniciar la conexión.

![Filtro tls: conexión con Wikipedia](capturas/04_tls.png)

![La misma vista que en HTTP, ahora ilegible](capturas/05_tls_cifrado.png)

## 6. Three-Way Handshake

Con el filtro `tcp.flags.syn == 1` ubiqué la conexión con neverssl.com. Ese filtro no muestra el ACK final, así que después filtré la conversación completa con `tcp.stream == 2`.

![Filtro tcp.flags.syn == 1](capturas/06_syn.png)

![Los tres paquetes del establecimiento de la conexión](capturas/07_handshake.png)

| Paquete | Quién lo envía | Función |
|---|---|---|
| SYN (394) | Mi máquina | Pide abrir una conexión. |
| SYN, ACK (398) | El servidor | Acepta y confirma que recibió el pedido. |
| ACK (400) | Mi máquina | Confirma la respuesta. La conexión queda abierta. |

## 7. Análisis de seguridad

**¿Por qué HTTP es inseguro?** Porque no cifra ni comprueba con quién hablo. Quien esté en el camino puede leer los datos y también modificarlos.

**¿Qué información se pudo observar?** El sitio, la ruta, el navegador, el sistema operativo, el idioma y el contenido de la página. Si hubiera iniciado sesión, también se vería la contraseña.

**¿Qué ventajas ofrece HTTPS?** Cifra el contenido, detecta si alguien lo modificó y verifica la identidad del sitio con un certificado.

**¿Cómo protegería una VPN?** Crea un túnel cifrado hasta su servidor. En una wifi pública nadie vería mis consultas DNS ni mi tráfico HTTP. Desde el servidor de la VPN hasta el sitio, HTTP sigue sin cifrar, así que la VPN no reemplaza a HTTPS.

## 8. Conclusiones y recomendaciones

La diferencia se ve a simple vista: la página HTTP se lee completa y la HTTPS no. Aun con HTTPS, el nombre del sitio puede quedar expuesto por DNS y al iniciar la conexión.

1. No escribir contraseñas ni datos personales en sitios que empiecen con http://.
2. Activar el modo solo HTTPS en el navegador.
3. Usar DNS cifrado, para que no se vean los sitios consultados.
4. Usar una VPN confiable en redes wifi públicas.
