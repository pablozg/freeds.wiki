# Wrong Datetime
En el pié de web de control de FreeDS se muestran varios datos, entre ellos la hora y fecha actual.

![wrong-datetime](./images/faq/wrong-datetime.png)

Si no es así, prueba desde la consola los siguientes comandos:

```
weblog 1
tzConfig CET-1CEST,M3.5.0,M10.5.0/3
```

FreeDS obtiene los datos mediante nuestra conexión a internet, a través de un [servidor NTP].
Si con esta solución no aparece, puede haber un error en:
- La conexión a internet
- Problemas con el DHCP
- Configuración de IP fija

Si no hay conexión a internet, no se verá la hora y no podran funcionar algunas opciones como:
- Modo programador

Para configurar tu zona horaria, consulta el fichero [zones.csv]

[servidor NTP]: https://es.wikipedia.org/wiki/Network_Time_Protocol
[zones.csv]: https://raw.githubusercontent.com/nayarsystems/posix_tz_db/master/zones.csv
