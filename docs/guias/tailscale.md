# Conectarte a la red del lab (Tailscale)

## Qué aprendes

- Instalar Tailscale en Windows, macOS o Linux.
- Unirte a la red privada (tailnet) del laboratorio usando tu propia cuenta personal.
- Comprobar el estado de la red con `tailscale status` y conectarte por SSH a `hp-node-01`.

## Qué necesitas

- Una cuenta personal compatible con Tailscale (Google, GitHub, Microsoft o correo personal). **Nunca** uses la cuenta compartida del laboratorio (revisa ADR-0002).
- Haber recibido la invitación por correo electrónico de parte de quien administra la tailnet (el plan gratuito admite hasta 6 usuarios; si no administras el servidor, consulta si corresponde compartir el nodo mediante *node sharing* o usar la red local del laboratorio).
- Tu usuario personal habilitado en `hp-node-01` (creado según S-02).

## Pasos

### 1. Instalar Tailscale en tu computador

Elige la opción según tu sistema operativo:

- **Windows:**
  1. Descarga el instalador oficial desde [tailscale.com/download/windows](https://tailscale.com/download/windows).
  2. Ejecuta el archivo `.exe` y completa el asistente de instalación.
  3. Abre los iconos ocultos de la barra de tareas (junto al reloj) y haz clic en **Tailscale**.

- **macOS:**
  1. Instala **Tailscale** desde la Mac App Store, o por terminal con Homebrew:
     ```bash
     brew install --cask tailscale
     ```
  2. Abre **Tailscale** desde la carpeta Aplicaciones y haz clic en su icono en la barra superior.

- **Linux (Ubuntu / Debian):**
  1. Ejecuta el instalador oficial en tu terminal:
     ```bash
     curl -fsSL [https://tailscale.com/install.sh](https://tailscale.com/install.sh) | sh
     ```
  2. Inicia el servicio y solicita el enlace de inicio de sesión:
     ```bash
     sudo tailscale up
     ```

### 2. Aceptar la invitación con tu cuenta personal

1. Abre el correo de invitación enviado desde la consola de Tailscale del laboratorio y haz clic en **Accept invite**.
2. Inicia sesión exclusivamente con **tu cuenta personal** (la misma a la que llegó la invitación).
3. En la aplicación de Tailscale de tu computador, haz clic en **Log in** / **Connect** (o abre en el navegador la URL que muestra `sudo tailscale up` en Linux) y autentícate con tu cuenta personal.
4. Si tienes más de una tailnet asociada a tu cuenta, selecciona la tailnet del laboratorio en el menú de Tailscale.

### 3. Verificar la conexión en la tailnet

Abre una terminal en tu computador y ejecuta:

```bash
tailscale status
```
Verás una lista con los equipos conectados a la red del laboratorio y tu propio equipo marcado como activo.
