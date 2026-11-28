<img width="927" height="326" alt="imagen" src="https://github.com/user-attachments/assets/15eeeab6-07dc-4dfd-810d-75f0943ff573" />


# TLS Handshake: la "S" de HTTPS
 
El envío de una petición por HTTPS empieza por TCP, un protocolo de transmisión que permite establecer un canal de comunicación entre dos computadoras. Con el canal creado, el protocolo TLS empieza la "negociación", donde define los algoritmos que va a utilizar para encriptar el canal. También autentica que el destino sea el correcto usando los certificados digitales, documentos que establecen que un dominio pertenece a una clave pública y que están firmados por una autoridad certificadora. Durante el handshake se genera una clave secreta compartida que nunca viaja por la red, y con ella se encripta el resto de la comunicación.
 
¿Por qué utiliza cifrados simétricos y asimétricos? Porque se complementan entre sí, ya que uno solo no resuelve todos los problemas. Se les dice simétricos y asimétricos porque usan la misma clave o claves distintas (una pública y una privada). El cifrado asimétrico se usa para acordar una clave secreta aunque alguien esté escuchando y para la autenticación mediante certificados y firmas. Como es lento y consume recursos, una vez acordada la clave se usa el cifrado simétrico, que permite manejar un mayor volumen de datos.




