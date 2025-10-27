






# Resultado de las pruebas

## Sanidad
<img width="700" height="700" alt="sanidad" src="https://github.com/user-attachments/assets/96e5d6eb-c7b9-46d7-8f66-51fb2f348cdb" />

Descripción:
Prueba corta de validación básica con 5 usuarios virtuales durante 1 minuto.
Resultados:

Éxito: 100% de peticiones correctas (0 errores 4xx/5xx).

p95: 2.14 s → muy por encima del objetivo de < 1s.

Comentario:
Se logró estabilidad total y sin errores, pero los tiempos de respuesta aún son altos, lo que indica que incluso en baja carga el backend o el proxy introduce latencia significativa.

## Escalamiento
<img width="700" height="700" alt="escalamiento" src="https://github.com/user-attachments/assets/2fa2a71d-902c-4fe2-be16-800ed464b73d" />

Descripción:
Prueba de carga progresiva con 6 usuarios virtuales por 8 minutos.
Resultados:

Éxito: 100% (902/902 peticiones correctas).

p95: 6.2 s → muy por encima del objetivo (<1s).

Comentario:
La aplicación mantuvo estabilidad y cero errores bajo carga creciente, pero el rendimiento se degrada severamente, lo que confirma que no es un problema de infraestructura (la VM large no mejoró el p95), sino de procesamiento interno o cuellos de botella en el proxy/API.

## Sostenida Corta
<img width="700" height="700" alt="sostenidaCorta" src="https://github.com/user-attachments/assets/48cedf15-004f-4296-9da3-8247f5ed7880" />

Descripción:
Prueba sostenida con 5 usuarios virtuales por 5 minutos.
Resultados:

Éxito: 100% (477/477 peticiones correctas).

p95: 3.01 s → nuevamente sobre el objetivo (<1s).

Comentario:
El sistema se mantuvo estable en el tiempo sin degradarse ni fallar, pero el tiempo de respuesta sigue alto y constante, lo que refuerza la hipótesis de que hay falta de optimización a nivel de código o configuración del proxy.



