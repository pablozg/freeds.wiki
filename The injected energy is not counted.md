# The injected energy is not counted
Partimos de una instalación de un inversor solar **[SolaX]** conectado mediante [Modbus] a un medidor de consumo [Eastron SDM230].

![solax-wifi-1](./images/faq/solax-wifi-1.png)

El inversor **[SolaX]** se conecta a la red WiFi mediante un **Pocket SolaX WiFi**.
Es muy importante introducir el firmware `618.00122.00_Pocket_WIFI_V2.033.20_20190313_UNLOCKED.usb_.zip`

![solax-wifi-2](./images/faq/solax-wifi-2.png)

Una vez instalado **FreeDS** en un [ESP32], teniendo el inversor **[SolaX]** y el [ESP32] en la misma red WiFi.

Si no se consigue leer el dato de la potencia inyectada a la red eléctrica
**es porque en la configuración del inversor [SolaX] está deshabilitado el control de inyección a red**.

Si no se quiere controlar la inyección desde el [SolaX] no hay que deshabilitar la opción `export control`.
En caso contrario subir el valor de la `potencia a controlar`.

Pasos para cambiar los parámetros de configuración al inversor **SolaX X1.1**:
- Settings **(clave de fabrica: 6868)**
- Export control
- Enable
- 2000

![solax-wifi-3](./images/faq/solax-wifi-3.png)

[SolaX]: https://www.solaxpower.com/
[Modbus]: https://es.wikipedia.org/wiki/Modbus
[Eastron SDM230]: ./Components.md
[ESP32]: ./Components.md
