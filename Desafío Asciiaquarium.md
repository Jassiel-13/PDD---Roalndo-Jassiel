# Actividad: Grabación de sesión con Asciinema

## 1. Inicia la grabación
```bash
asciinema rec
```

En el terminal, identifica tu grabación escribiendo tu nombre o identificador precedido por `#`.  
Ejemplo:
```bash
# Rolando Jassiel
```

---

## 2. Actualización del sistema
Ejecuta los siguientes comandos:
```bash
sudo apt update
sudo apt upgrade -y
```

---

## 3. Ejecuta comandos básicos de Linux
Ejecuta al menos cinco comandos. Algunos ejemplos:
```bash
whoami
pwd
ls -l
top
uname -a
```

Puedes utilizar otros comandos que demuestren tu familiaridad con la terminal de Linux.

---

## 4. Programas decorativos o visuales
Instala programas adicionales:
```bash
sudo apt install sl cowsay fortune
```

Ejemplos de uso:
```bash
fortune | cowsay
sl
```

---

## 5. Asciiquarium (cierre visual)
Instala y ejecuta **asciiquarium**:
```bash
sudo apt install libcurses-perl
wget https://raw.githubusercontent.com/cmatsuoka/asciiquarium/master/asciiquarium
chmod +x asciiquarium
sudo mv asciiquarium /usr/local/bin/
```

Ejecuta el programa:
```bash
asciiquarium
```

---

## 6. Finaliza la grabación
Presiona:
```
Ctrl + D
```

Copia y guarda el enlace generado por Asciinema.

---

## 7. Enlace de la grabación
[🎥 Ver grabación en Asciinema](https://asciinema.org/a/G9tK5PeeBQSCOgAbMXrxm4zok)
