# 4.1.3 Activación de autenticación de dos factores (2FA)


## Descripcion

Como usuario registrado, quiero poder activar la autenticación de dos factores en mi cuenta para aumentar la seguridad de mi información profesional.


![image](https://github.com/user-attachments/assets/eb532145-9438-4b24-8a01-b2f17ac1f3c3)


![image](https://github.com/user-attachments/assets/8108198b-6f41-40ab-ae6d-e1adf04f7d06)



## Criterios de Aceptación


1.	El usuario debe poder acceder a la configuración de seguridad de su cuenta para activar el 2FA.


2.	El sistema debe ofrecer al menos dos opciones de 2FA: mediante aplicación de autenticación y mediante SMS.


3.	Para la opción de aplicación de autenticación, el sistema debe generar un código QR que el usuario pueda escanear.


4.	Para la opción de SMS, el sistema debe verificar el número de teléfono del usuario antes de activar el 2FA.


5.	El usuario debe confirmar la activación del 2FA ingresando un código de verificación.


6.	Una vez activado el 2FA, el sistema debe requerir el segundo factor en cada inicio de sesión.


7.	El sistema debe proporcionar códigos de respaldo que el usuario pueda guardar para casos de emergencia.


8.	Debe haber una opción para desactivar el 2FA, que requiera confirmación adicional (como ingresar la contraseña).


9.	El usuario debe recibir una notificación por correo electrónico cuando se active o desactive el 2FA en su cuenta.
## Diagrama árbol de utilidades
![Untitled diagram-2024-11-11-234312](https://github.com/user-attachments/assets/dcfb8790-8ee3-42db-b670-977e481ec45c)