---
tags:
  - Devnotes
  - borradores_reglas
---
# Descripción de la mecánica

La clase de un personaje representa su oficio como aventurero. En total, hay **diez clases jugables**. 

La **clase principal** se escoge en nivel 1. Cada clase otorga un bono de +10 a su habilidad principal. Así mismo, cada clase otorga una técnica mayor y dos técnicas menores que determinan sus acciones especiales y únicas, distintas a las de otras clases. Finalmente, la clase determina la cantidad de salud base que tiene el personaje.

La **subclase** de un personaje representa la especialización que tiene en su oficio como aventurero. La subclase se escoge en nivel 1. Cada clase tiene **dos subclases**. Cada subclase otorga un bono de +5 a tres habilidades distintas, que se consideran las habilidades secundarias del personaje. Así mismo, cada subclase otorga una técnica menor al nivel 1 y otra más al nivel 3.

La **clase terciaria** de un personaje representa el desarrollo que el aventurero tuvo en su oficio como aventurero. Se puede escoger al llegar al nivel 3. Es un grado adicional de especialización con respecto a la subclase. La clase terciaria puede ser una bifurcación del oficio principal del personaje para buscar mayor versatilidad, o puede ser una intensificación de su arquetipo inicial, que le quita versatilidad pero le suma efectividad en el nicho de su carrera. Cada clase terciaria otorga un bono de habilidades al nivel 3 y una técnica menor al nivel 3 y otra más al nivel 5. 

En síntesis, hay **diez clases**, **veinte subclases** y **veinticuatro clases terciarias**. Para un total de **cincuenta y cuatro clases**.

[[ Lista de habilidades]] para referencia.

![[clases.png]]

Diagrama de flujo que demuestra la relación entre todas las clases del juego.

---

# Lista de clases

Acá están enumeradas en las 54 clases de Infame Frontera.

## Clases principales


|   **Nombre**    | **Salud** | **Hab +10**  |          **Rol**           | **Técnica mayor** |                                                        **Efecto de la técnica**                                                         |
| :-------------: | :-------: | :----------: | :------------------------: | :---------------: | :-------------------------------------------------------------------------------------------------------------------------------------: |
|   **Bárbaro**   |    12     |  Atletismo   |           Tanque           |      Trance       |                                                 Mejora ataque o defensa según subclase.                                                 |
|   **Cazador**   |     6     |  Armamento   | Daño con armas a distancia |      Rastreo      |                                            Facilita el combate contra un enemigo particular.                                            |
|   **Clérigo**   |    12     |   Religión   |      Sanar a aliados       |      Fervor       |             Hechizos reciben un bono correspondiente a su deidad de adoración. Puede usar religión en lugar de hechicería.              |
|   **Goecio**    |     6     |  Ocultismo   |       Daño con magia       |     Familiar      |                  Compañero animal que apoya al goecio. Otorga bonos de hechicería y extiende el rango de los hechizos.                  |
|  **Guerrero**   |    10     |   Armadura   | Daño con armas en general  |   Artes Bélicas   |                            Una acción adicional por turno. Las acciones posibles son exclusivas a la clase.                             |
|  **Mercader**   |    10     |  Persuasión  |      Utilidad general      |      Fortuna      |                      Permite hacer un tiro de dado adicional para mejorar la probabilidad de los tiros de prueba.                       |
| **Noúmenologo** |    10     |   Alquimia   |  Producir objetos mágicos  |    Fabricación    |       Encierra efectos de hechizos en objetos artesanales que pueden ser usados por cualquiera y no consumen cargas de hechizos.        |
|   **Pícaro**    |     6     |    Sigilo    |   Sigilo y daño crítico    |     Emboscada     |                                    Bonificación adicional al daño crítico de los ataques sigilosos.                                     |
| **Taumaturgo**  |     6     |  Hechicería  | Utilidad general con magia |  Cardar y Sellar  |                                Otorga múltiples bonuses y posibilidades a las capacidades de hechicería.                                |
|  **Trovador**   |    10     | Performática |      Apoyo a aliados       |    Suscitador     | Observa el estado anímico de otro y le dedica una canción que apela a sus emociones. Provoca efectos distintos según el ánimo del otro. |

## Clases secundarias

|     **Nombre**     | **Disponible para** |              **Habs +5**              |                    **Descripción**                     |
| :----------------: | :-----------------: | :-----------------------------------: | :----------------------------------------------------: |
|   **Furibundo**    |       Bárbaro       |  Armamento, Percepción, Performática  |                    Berserk brutal.                     |
|   **Aguerrido**    |       Bárbaro       | Armamento, Percepción, Supervivencia  |                    Tanque de aggro.                    |
|    **Montaraz**    |       Cazador       |   Sigilo, Percepción, Supervivencia   |                  Cazador de animales.                  |
|    **Coronero**    |       Cazador       | Persuasión, Percepción, Supervivencia |                    Cazarecompensas.                    |
|   **Penitente**    |       Clérigo       |    Hechicería, Medicina, Ocultismo    |                    Monje instruido.                    |
|     **Adalid**     |       Clérigo       |     Armamento, Armadura, Medicina     |                   Soldado fervoroso.                   |
|     **Brujo**      |       Goecio        |   Alquimia, Hechicería, Percepción    |       Aquel que invoca y materializa la maldad.        |
|    **Mudapiel**    |       Goecio        |   Supervivencia, Hechicería, Sigilo   |                     Cambia-formas.                     |
|   **Almogávar**    |      Guerrero       |      Armamento, Maña, Percepción      |                   Hostigador ligero.                   |
|    **Hidalgo**     |      Guerrero       |    Armamento, Medicina, Persuasión    |               Caballero bien petrechado.               |
| **Contrabandista** |      Mercader       |       Maña, Percepción, Sigilo        |                  Comerciante ilícito.                  |
|    **Gremial**     |      Mercader       |  Percepción, Supervivencia, Academia  |               Comerciante institucional.               |
|   **Apotecario**   |     Noúmenologo     | Percepción, Supervivencia, Hechicería |                   Cientifico arcano.                   |
|   **Exorcista**    |     Noúmenologo     |  Religión, Ocultismo, Supervivencia   |              Aquel que expulsa la maldad.              |
|     **Ratero**     |       Pícaro        |      Maña, Percepción, Armamento      |       Ladrón especializado en hurtar bolsillos.        |
| **Apartamentero**  |       Pícaro        |    Maña, Percepción, Supervivencia    |        Ladrón especializado en saquear lugares.        |
|    **Erudito**     |     Taumaturgo      |     Academia, Religión, Ocultismo     |        Estudioso general de las artes arcanas.         |
|      **Mago**      |     Taumaturgo      | Percepción, Ocultismo, Supervivencia  |                  Arcanista de campo.                   |
|     **Juglar**     |      Trovador       |     Percepción, Maña, Persuasión      |        Artista ambulante en busca de riquezas.         |
|    **Agitador**    |      Trovador       |   Percepción, Armamento, Persuasión   | Caudillo de una causa particular, creador de cátervas. |

## Clases terciarias


| **Nombre**          | **Disponible para (secundaria)** | **Disponible para (primaria)** | **Habs +3**               | **Descripción**                                                                                      |
| ------------------- | -------------------------------- | ------------------------------ | ------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Pirata**          | Furibundo, Contrabandista        | Bárbaro, Mercader              | Armamento, Persuasión     | Saqueador profesional de alta mar.                                                                   |
| **Domador**         | Aguerrido, Montaraz              | Bárbaro, Cazador               | Supervivencia, Percepción | Entrenador de bestias.                                                                               |
| **Abominable**      | Furibundo, Aguerrido             | Bárbaro                        | Armamento, Atletismo      | Berserk demasiado enojado para morir.                                                                |
| **Inquisidor**      | Coronero, Apartamentero          | Cazador, Pícaro                | Persuasión, Maña          | Detective de moralidad cuestionable.                                                                 |
| **Banderante**      | Coronero, Montaraz               | Cazador                        | Supervivencia, Percepción | Conquistador de la frontera salvaje.                                                                 |
| **Hierofante**      | Penitente, Apotecario            | Clérigo, Noúmenologo           | Alquimia, Religión        | Aquel que bendice y muestra lo sagrado.                                                              |
| **Teólogo**         | Penitente, Erudito               | Clérigo, Taumaturgo            | Ocultismo, Religión       | Estudioso de lo sagrado.                                                                             |
| **Demonólogo**      | Adalid, Exorcista                | Clérigo, Noúmenologo           | Alquimia, Armamento       | Aquel que aniquila toda maldad.                                                                      |
| **Predicador**      | Adalid, Agitador                 | Clérigo, Trovador              | Performática, Religión    | Pregonero religioso que despierta fervor en otros.                                                   |
| **Cruzado**         | Adalid, Hidalgo                  | Clérigo, Guerrero              | Armamento, Religión       | Campeón de la iglesia.                                                                               |
| **Apóstol**         | Adalid, Penitente                | Clérigo                        | Religión, Medicina        | Místico eclesiástico de enorme fe.                                                                   |
| **Malefactor**      | Brujo, Apotecario                | Goecio, Noúmenologo            | Alquimia, Hechicería      | Experto en maldiciones.                                                                              |
| **Quelifista**      | Brujo, Erudito                   | Goecio, Taumaturgo             | Ocultismo, Hechicería     | Estudioso de toda herejía.                                                                           |
| **Bestia Humana**   | Mudapiel, Mago                   | Goecio, Taumaturgo             | Sigilo, Hechicería        | Hechicero  vuelto quimera para superar los limites humanos.                                          |
| **Profano**         | Brujo, Mudapiel                  | Goecio                         | Ocultismo, Hechicería     | Campeón de un señor oscuro.                                                                          |
| **Brigante**        | Almogávar, Ratero                | Guerrero, Pícaro               | Sigilo, Armamento         | Atracador violento.                                                                                  |
| **Cantor de Gesta** | Almogávar, Agitador              | Guerrero, Trovador             | Performática, Armamento   | Poeta que exalta y ensalza a los soldados.                                                           |
| **Campeador**       | Almogávar, Hidalgo               | Guerrero                       | Armamento, Armadura       | Experto en estrategia militar.                                                                       |
| **Cortesano**       | Gremial, Juglar                  | Mercader, Trovador             | Maña, Percepción          | Maestro de la intriga cercano a las altas esferas del poder.                                         |
| **Caravanero**      | Gremial, Contrabandista          | Mercader                       | Persuasión, Supervivencia | Completo experto de la supervivencia y el comercio.                                                  |
| **Arúspice**        | Apotecario, Exorcista            | Noúmenologo                    | Alquimia, Ocultismo       | Ocultista capaz de absorber cualidades de bestias y monstruos para manifestarlas en objetos mágicos. |
| **Potentado**       | Apartamentero, Ratero            | Pícaro                         | Maña, Sigilo              | Líder criminal.                                                                                      |
| **Maese**           | Erudito, Mago                    | Taumaturgo                     | Hechicería, Academia      | Hechicero de enorme poder.                                                                           |
| **Virtuoso**        | Agitador, Juglar                 | Trovador                       | Performática, Academia    | Artista de gran influencia.                                                                          |
