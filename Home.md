Welcome to the jrpg-2017b-cliente wiki!

# Asignar puntos de Skills:

## Acá voy a definir el diagrama de metodos para la asignación de puntos. Tambien voy a dejar en claro como debería quedar:

### _Dentro de la clase MenuAsignarSkills, tenemos la ventana que nos deja modificar los puntos de Skill:_

**Todo está en el constructor de la ventana, así funcionan los Jpane's:** Por lo tanto describo botones y labels.

El botón Confirmar, se llama button confirm: por defecto está deshabilitado, debería estar habilitado.
Evía la confirmación, entrega los puntos a personaje y cierra la ventana, no hya mucho misterio.

El botón cancelar, se llama buttonCancel: cancela toda la transacción, no tiene misterio. Si no se modifica nada, confirmar y cancelar harán basicamente lo mismo.

Botones de bajar atributo: Por defecto están deshabilitados, ya que para modificar todos los puntos, hay que tocar el boton correspondiente.
Minus de fuerza: Se llama buttonMinus, y al tocarlo, verifica que los puntos sean mayores a los puntos con los que se comenzó, si es así, y ya no quedaban puntos a asignar, verifica que INT y DEX no esten en su maximo, para volver a habilitar sus botones de Bonus(No necesito verificar la STR porqeu acabo de bajarla).
Si aun quedaban puntos, habilita todos, lo que es un error, debería hacerlo en cualquier caso.
Pregunta por deshabilitar el boton de Confirmar, cosa que es innecesaria.
Se puede factorear la habilitación final, ya que ocurre siempre.

Minus de inteligencia y destreza: iguales al anterior, con los correspondientes (buttonMinus1 y buttonMinus2)

Botones de subir atributo: Por defecto estan deshabilitados. Como la ventana debe abrirse siempre, debería testear primero si hay puntos disponibles para habilitarlos.
Bonus de Fuerza: Se llama buttonMore  y al activarse se fija que queden puntos a asignar y que la label de Fuerza sea distinta de 200. Corregir para que vea por los valores siguientes, que son lo que lo deshabilitan, no los actuales. Otra variante es ya subir los puntos de fuerza y bajar los a asignar.
Habilita el boton Confirmar, cosa innecesaria.
Habilita el boton para bajar fuerza, en cualquier caso.
Deshabilita los 3 botones de subir atributo, si no quedan puntos.
De cumplirse la condicion, deshabilita el boton, refactorear a un else.

Bonus de Inteligencia y Destreza: lo mismo que el anterior (buttonMore1 y buttonMore2)

A añadir: boton de Resetear puntos: debería estár habilitado siempre, reseteando los puntos a la base del personaje, y permitiendo subir todos los puntos acumulados desde el nivel 1.
Deshabilita los botones minus, habilita los bonus, habilita el confirmar y cancelar, y resetea las variable de skills.