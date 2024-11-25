# 4.1.4 Recuperación de contraseña

## Descripción


Como usuario registrado, quiero poder recuperar mi contraseña en caso de olvidarla, para poder acceder nuevamente a mi cuenta




![image](https://github.com/user-attachments/assets/83bacd1e-0f36-47af-bfd1-ad5253820c12)




## Criterios de Aceptación


1.	Debe haber un enlace claramente visible en la página de inicio de sesión para "Olvidé mi contraseña".


2.	Al hacer clic en el enlace, se debe mostrar un formulario solicitando el correo electrónico asociado a la cuenta.


3.	El sistema debe verificar que el correo electrónico ingresado corresponda a una cuenta existente.


4.	Si el correo es válido, el sistema debe enviar un enlace de recuperación con un token único y de tiempo limitado.


5.	El enlace de recuperación debe dirigir al usuario a una página donde pueda establecer una nueva contraseña.


6.	La nueva contraseña debe cumplir con los requisitos de seguridad establecidos (longitud mínima, caracteres especiales, etc.).


7.	Una vez cambiada la contraseña, el usuario debe recibir una confirmación por correo electrónico.


8.	El sistema debe invalidar el token de recuperación después de su uso o expiración.


9.	Si el usuario tiene habilitada la autenticación de dos factores, se debe requerir una verificación adicional antes de permitir el cambio de contraseña.
## Diagrama árbol de utilidades
![Untitled diagram-2024-11-11-234524](https://github.com/user-attachments/assets/fd34c89a-74cc-40a5-8636-b0e6e2094fa6)

