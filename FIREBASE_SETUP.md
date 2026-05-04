# Configuración de Firebase – BabyShower

Proyecto dedicado exclusivamente al Baby Shower.

```text
Project ID:   babyshower-b8380
Database URL: https://babyshower-b8380-default-rtdb.firebaseio.com
```

## Estructura de datos

```
gifts/
  cambiador_portatil/    ← ID del regalo
    name:    "Cambiador Portátil"
    icon:    "baby_changing_station"
    total:   1            ← unidades disponibles
    claimed: 0            ← unidades reclamadas (se incrementa con transacción)

rsvps/
  -push_id/
    name:        "Nombre del invitado"
    email:       "email@ejemplo.com"
    guests:      "2"
    dietary:     "Sin restricciones"
    attending:   "Sí asistiré"
    message:     "Mensaje opcional"
    gift_id:     "cambiador_portatil"   ← null si no eligió regalo
    gift_name:   "Cambiador Portátil"   ← null si no eligió regalo
    event:       "Baby Shower – 9 de mayo de 2026"
    timestamp:   1234567890000
```

## Inicialización de regalos

La página inicializa el nodo `gifts` automáticamente la primera vez que se carga,
siempre que el nodo no exista. Si necesitas resetear los regalos:

1. Ve a Firebase Console → Realtime Database.
2. Elimina el nodo `gifts`.
3. Recarga la página — se recreará vacío.

Para resetear solo las reclamaciones sin borrar la estructura:
- Edita cada `gifts/{id}/claimed` y ponlo en `0`.

## Reglas de seguridad (recomendadas)

Reemplaza las reglas de test mode en Firebase Console → Realtime Database → Reglas:

```json
{
  "rules": {
    "gifts": {
      ".read": true,
      "$giftId": {
        ".read": true,
        "claimed": {
          ".write": true,
          ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() <= root.child('gifts').child($giftId).child('total').val()"
        }
      }
    },
    "rsvps": {
      ".read": true,
      "$rsvpId": {
        ".write": true,
        ".validate": "newData.hasChildren(['name', 'email', 'guests', 'attending', 'timestamp'])"
      }
    }
  }
}
```

Estas reglas garantizan que:
- Los regalos solo se pueden leer públicamente.
- `claimed` solo se puede incrementar hasta el valor de `total`.
- Los RSVPs requieren campos mínimos.

## Monitoreo en tiempo real

En Firebase Console → Realtime Database → Datos puedes ver:
- Quién se confirmó y con qué regalo.
- Cuántas unidades quedan de cada regalo en tiempo real.

Deja esa pestaña abierta durante el evento para seguimiento en vivo.
