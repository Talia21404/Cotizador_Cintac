# Cotizador de fletes marítimos CINTAC (Flask)

Cotizador web para fletes Asia → Valparaíso / San Antonio, según lo descrito en los informes del proyecto.

## Uso
```
pip install -r requirements.txt
python app.py            # http://127.0.0.1:5000
```
La primera vez crea la cuenta `admin` e imprime su contraseña en la consola (o usa la variable `ADMIN_INICIAL`).
Más cuentas: `python app.py crear-usuario NOMBRE [--admin]`.
Pruebas: `python test_app.py`.

## Qué incluye
- Inicio de sesión, roles usuario / administrador, bloqueo tras 5 intentos fallidos, sesión de 30 min, token CSRF, cierre de sesión solo por POST.
- Carga de planilla .xlsx (≤ 5 MB, hoja «Tarifas»): reconoce columnas por encabezado, valida cada fila, pide corregir/ignorar las inválidas (incluida Clave inconsistente) y elegir una fila por ruta repetida. Se conservan las últimas 5 planillas, una vigente.
- Cotización por peso (combinaciones 20' de 23 t y 40' de 25 t, la más económica marcada) o por contenedores; rango mín–máx en US$ y CLP.
- Dólar observado de mindicador.cl (timeout 3 s, caché 1 h, respaldo 30 días, siempre editable).
- Arancel (0 % con TLC / 6 %) e IVA 19 % sobre el valor CIF, si se informa el valor de la mercancía.
- Historial con número correlativo.

## Importante
Las tarifas de la planilla de ejemplo son ilustrativas. Cargue la planilla real de CINTAC.
Para producción: defina `SECRET_KEY`, sirva con gunicorn detrás de HTTPS y use PostgreSQL.
