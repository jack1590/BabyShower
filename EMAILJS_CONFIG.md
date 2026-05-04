# Configuración de EmailJS

Reutiliza la cuenta EmailJS del proyecto GenderReveal.

## Credenciales

```text
Service ID:          service_y1ngbpb
Public Key:          YOmVhs9fDFCrvbXrD
Admin Template ID:   template_xchd5rh
Admin Email:         jcarl.30@gmail.com
```

## Variables que envía la página (template_xchd5rh)

Actualiza el body de `template_xchd5rh` en el dashboard de EmailJS para incluir estas variables:

```text
guest_name
guest_email
guest_count
dietary_notes
attending
message
gift_name         ← NUEVO: nombre del regalo reservado, o "Sin regalo"
event_name
event_date
to_email
```

## Body sugerido para el template

```
Hola,

Nueva respuesta para el Baby Shower:

Nombre:      {{guest_name}}
Email:       {{guest_email}}
Invitados:   {{guest_count}}
Asistencia:  {{attending}}
Restricciones: {{dietary_notes}}
Regalo:      {{gift_name}}
Mensaje:     {{message}}

Evento: {{event_name}} — {{event_date}}

---
Notificación automática desde la página BabyShower.
```

## Subject sugerido

```
Nueva confirmación Baby Shower: {{guest_name}} — {{attending}}
```

## Actualizar el template

1. Ve a https://dashboard.emailjs.com/admin/templates
2. Abre `template_xchd5rh`.
3. Agrega `{{gift_name}}` al body (el template actual del GenderReveal no lo tiene).
4. Guarda. Los cambios aplican de inmediato sin tocar el código.

## Confirmar funcionamiento

1. Completa el RSVP en la página con tu propio email.
2. Revisa que llegue el correo a jcarl.30@gmail.com.
3. Verifica en https://dashboard.emailjs.com/admin/logs que el email aparezca como enviado.

## Nota sobre el template de invitados

El template `template_icgf8ur` (confirmación al invitado) no está activo en esta versión.
Si quieres activarlo, asegúrate de crear o adaptar un template específico para Baby Shower
para que el texto no haga referencia al Gender Reveal.
