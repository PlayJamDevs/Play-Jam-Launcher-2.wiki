![image](https://github.com/PlayJamDevs/Play-Jam-Launcher-2/assets/111393321/f56d8faa-4ea1-4837-a07d-bbf4325884fa)

Cada submenu de juego presentaría la misma estructura en principio.

A la izquierda, todos los titulos y un indicador para que sepamos en cual estamos parados.
A la derecha, el panel con los siguientes items:

* **Titulo**: Título del juego 😜
* **Año**: año
* **Autor**: nombre del estudio o responsable (separar con comas si son muchos)
* **Link**: link directo al juego en itch.io o Steam, el link principal
* **Descripcion**: descripcion del juego.
* **QR**: el QR debe ir en la parte superior derecha o inferior izquierda y debe generarse automaticamente a partir de la url principal que lleva al juego.

Para generar una textura QR, se puede usar el siguiente metodo:

```
var qr_code: QrCode = QrCode.new()

# choose the level of error correction (LOW, MEDIUM, QUARTILE, HIGH)
qr_code.error_correct_level = QrCode.ERROR_CORRECT_LEVEL.LOW

var texture: ImageTexture = qr_code.get_texture("Godot") # Add your text here

var qr_code_image := $Path/To/QrCodeImage
qr_code_image.texture = texture
```

Los datos de los juegos serán leídos de un JSON que deberá estar ubicado en la raíz de la carpeta del juego.