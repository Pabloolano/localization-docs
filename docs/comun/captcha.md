# Captcha de alta

reCAPTCHA v3 (invisible) en el alta del sitio (`/web/signup`), por compañía. El inicio de sesión **no** pide captcha.

1. Registrá el dominio en [Google reCAPTCHA v3](https://www.google.com/recaptcha/admin) y obtené site key + secret.
2. `Ajustes → Empresas` → la compañía → pestaña **Captcha Settings**.
3. Activá **Use reCAPTCHA v3**.
4. Pegá site key y secret. Score mínimo (default 0.5).
5. Guardá. Probá `/web/signup`. Score bajo o sin token: *Captcha verification failed*.

![Pestaña Captcha en la empresa](img/odoo-captcha.jpg)

Sin las dos claves, el alta falla. No afecta a quien ya está autenticado.
