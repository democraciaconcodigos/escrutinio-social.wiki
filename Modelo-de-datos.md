## Diagrama

Actualmente esta este el diagrama de modelos 

![](https://yuml.me/1b16581c)

## Descripción

En el [modelalo actual](https://github.com/democraciaconcodigos/escrutinio-social/wiki/Modelo-de-datos) una elección tiene muchas opciones asociadas (relacion m2m `Eleccion <-> Opcion`). Una opción representa no sólo las opciones partidarias, sino los votos no positivos como blanco y nulo y otras informaciones como el total de electores, etc. Básicamente, refiere a cualquier fila a completar en la carga de datos. 

Luego, una mesa, que está relacionada a la elección, permite registrar el resultado para la opción en esa mesa a través del modelo `VotoMesaReportado` y `VotoMesaOficial`.  El conjunto de estas instancias para una mesa configura los resultados del acta. 



### Cómo actualizar el diagrama

Este diagrama se obiene a traves de [django-yuml](https://github.com/mgaitan/django-yuml). 

- Instalar la versión modificada con `pip install git+https://github.com/mgaitan/django-yuml`
- Agregar `django_yuml` en `INSTALLED_APPS`
- `python manage.py yuml fiscales elecciones`
- Copiar el código resultante en https://yuml.me/diagram/scruffy/class/draw