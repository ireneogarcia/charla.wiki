1. Hola, buenos días, como ya sabeis vamos a hablar en esta charla vamos a hablar de las FPGAs pero antes debéis saber quien es Juan González Gómez (Obijuan), ¿Quién es? Obijuan es digamos el predicador de las fpga´s actualmente va por toda España dando a conocer la revolución de las Fpga’s libres por tanto, que mejor que sus diapositivas para poder mostrar como si de él se tratase que son las FPGAs libres y todo lo que conllevan.

Doctor en Robótica por la Universidad Autónoma de Madrid, con mención europea 
Ingeniero Superior de Telecomunicaciones por la Universidad Politécnica de Madrid
Creador del tutorial esencial para iniciarse en las FPGA´s 

3. Si os dais cuenta tenemos actualmente unas tecnologías que son alucinantes, que están por todos lados, tenemos: móviles, proyectores, portátiles… tenemos de todo, pero sin embargo podriamos decir que son cajas negras, en el sentido de que son cosas alucinantes, pero tú las compras y las usas y ya está, pero no está pensado para que nosotros podamos ver cómo están hechas, por ejemplo las compañías no te dicen: este móvil tiene estos planos, lo puedes abrir así... y eso es algo frustante para la gente inquieta y con espíritu maker. 

4. Por esto surge la idea del patrimonio tecnológico de la humanidad que, frente a un mundo en el que tenemos todos cajas negras las cuales solo nos dejan comprar, pero no podemos compartir ni diseñar o aprender de lo que hacen otros, pues surge la idea de patrimonio tecnológico de la humanidad es justo lo contrario. Es como: “oye y porque no creamos tecnología que sea totalmente libre, de forma que cualquier persona pueda:ver los planos, pueda estudiar que pueda hacer lo que quiera”.
Todo esto empezó con el software libre a mitad de los años 80, ya que programadores se frustraban al no poder ver o tener el código, entonces lanzaron el movimiento del software libre . Esto se extendió y luego en el año 2000 llegaron los electrónicos e informáticos y empezaron a crear comunidades para aplicar a la electrónica y surgió la idea de hardware libre. Luego en el 2005 se catalizó con el proyecto Arduino, que ha sido el que lo ha llevado a todos lados. Luego surgió el proyecto RepRap en 2008 donde Adrián Boyer propuso la primera impresora 3D libre y entonces el patrimonio se enriqueció muchísimo, podíamos construir impresoras y podíamos crear piezas físicas libres que ya podíamos empezar a compartir con todo el mundo. Pero fijaos que todos estos avances siempre los han hecho personas, no gobiernos o las industrias. Siempre son las comunidades, es decir las las personas, recae sobre nosotros la responsabilidad ya que si nosotros no hacemos esto nadie lo va a hacer por nosotros, la industria no va a llegar y nos va a dar acceso, tenemos que ser nosotros lo que los creemos.                      


5. Entonces vamos más allá, supongo que todos conocéis arduino, pues bueno, te bajas el programa y dices vale es hardware libre tienes todos los esquemas, tienes el PCB, tienes toda la información de todo pero de repente te encuentras unas cajas negras ahí que son unos chips y dices: bien estos chips los compro, me monto un Arduino o un diseño derivado pero… yo no sé cómo está hecho ese chip, si al final se dejan de fabricar esos chips pues adiós a tu trabajo o quizás tienes esa curiosidad de decir: “vaya pero cómo se hacen los chips yo quiero poder hacerlos”. Pues ese es el reto bajar al siguiente nivel, ya que la industria no lo va a hacer vamos a hacerlo nosotros. 

6. Si vamos al interior de los chips digitales hay muchos niveles nosotros nos vamos a quedar solo en el primer nivel que es el de electrónica digital. Son unas cosas que sólo trabajan en binario con los números 1 y 0 y lo único que hacen es que: manipulan almacenan y que transportan estos bits, no hacen nada más. 

7. Y da igual lo complicado que sea el chip podemos coger el último ARM, el ultimo i7, da igual, todo al final se basa en los tres componentes principales que son:
- las puertas lógicas que nos permiten manipular los bits
- los biestables que nos permiten almacenarlos
- los cables que nos permiten unirlos
No hay nada más , todo se construye a base de estas cosas tan sencillas. Si unes biestables tienes un registro, con varios registros tienes una memoria, con puertas lógicas haces multiplexores, alu , finalmente combinándolas inteligentemente pues creas tus diseños digitales.
8. Y mucho podéis pensar… la electrónica digital son tres cosas básicas pero es súper difícil o es un rollo, pues existe una aplicación llamada circuit scramble que la gente esta viciada y justamente lo que haces es electrónica digital, son circuitos circuitacionales y algunos secuenciales. El problema que habíamos tenido hasta ahora era la implementación de la electrónica digital. Tu diseñabas un circuito digital o simuladas pero luego implementarlo físicamente pues era un latazo y para eso vienen las FPGA's para hacérnoslo más fácil

10. (Info en la diapositiva)

11. La FPGA es una idea en la cual cogemos los tres componentes principales: las puertas lógicas los biestables, puertas lógicas y los cables y lo vamos a meter en un chip sin conectar, quedaría una matriz con todos los componentes. 

12. La idea con las FPGA es que inicialmente está en blanco digamos que la FPGA están no configurada. Porque están los elementos ahí, sin conectar, sin alimentar ni nada y de repente dices: “bueno yo quiero un circuito”.

13. Quiero establecer estas uniones y tal, pues lo sintetizas en la FPGA y con bits se establece su unión. 

14. Pero lo interesante de esto es que si tú ahora quieres cambiarlo solo tienes que crear el nuevo circuito, sintetizas en la FPGA, se pasa el bitstream y ya tendrías el circuito deseado en tu FPGA.

15. Esto quiere decir que la fpga es reconfigurable y como veis tenemos circuitos digitales bajo demanda, si yo ahora quiero controlador VGA pues te lo bajas o lo diseñas tú y ya lo tienes, que ahora quiero un microcontrolador, pues más de lo mismo no tengo que ir ni a una tienda a comprarlo.

16. Si os fijáis esto recuerda las impresoras 3D, ya que las FPGA serían como las impresoras 3D de los circuitos digitales. Con el chip puedes meter el circuito que quieras dentro del límite de recursos que tengas en esa FPGA, pero al final tienes físicamente un chip con el circuito que tú quieres. 

17. Si lo fabricásemos un chip tal cual sería más óptimo y más rápido, es decir la FPGA no te da tanto como si lo fabricaras, pero es una aproximación muy buena. 

(Carlos iii)

18. En la actualidad los circuitos digitales se diseñan utilizando el lenguaje descripción hardware y fundamentalmente son dos: Verilog (HDL) y el VHDL. La idea es que normalmente piensas gráficamente y eso está muy bien para condensar la información y entenderlo pero tú eso después lo transcribes a un fichero de texto. Es como si estuvieras programando, pero no, aquí realmente lo que estamos haciendo es describiendo cómo es el hardware que queremos que esté físicamente en nuestra FPGA. 

19. Con los ficheros de descripción hardware podemos hacer tres cosas una vez que tienes tu diseño hecho tu controlador:
-Por un lado, puedes hacer la simulación para ver las formas de onda y los bits y ver si el circuito hace lo que tiene que hacer
- Por otro lado, podéis realizar la síntesis que es pasar el fichero en HDL y generar el bitstream, que va a configurar la FPGA
- Luego por otro lado, con ese mismo HDL podéis hacer también la fabricación de chips, la fabricación es mucho más complicada pero el fichero HDL es el primer paso.

20. Lo que ocurre con todo esto es que ahora el hardware, los circuitos digitales, ya se tratan como si fuese software, es decir, tú ahora manejas las mismas herramientas que usamos con el software: repositorios, Internet, editores de texto y puedes compartir hardware tal y como he dicho antes: yo puedo diseñar un procesador, lo subo el repositorio y cualquier persona del mundo lo baja lo sintetiza el FPGA y ya lo tiene.

21. Las FPGA son volátiles, es decir, tú tienes tu FPGA le quitas la alimentación y se pierden todas las uniones, tu circuito desaparece, entonces lo que se suele hacer es que se sitúa una memoria de configuración fuera de la FPGA, esta memoria es no volátil y se almacena el bitstream, cuando tu arrancas la placa se configura la FPGA y luego si quisieras cambiarla desde un PC, un Arduino, una Raspberry Pi… le cargas el bitstream y en cuanto arranque la FPGA aparecería tu circuito

23. Las FPGA se conocen desde hace 30 años, no es tecnología nueva, al igual que las impresoras 3D viene de los años 80. Pero qué ocurre, que los fabricantes no te dan la información. Si bien en la cultura los procesadores sí que te dan la información, no de cómo está hecho el chip por dentro, pero si hacen un procesador te dan: el set de instrucciones, como se codifica para que tú puedas hacer tu compilador. Esa cultura está siempre en las CPU's, pero en las FPGA's no, en las FPGA te dicen: “mira esta es la FPGA y te doy la placa junto con mis herramientas, toma aquí las tienes, no te voy a explicar nada de cómo está hecho por dentro porque no tienes que saberlo, tu usa mis herramientas”. Pero puede ocurrir que a ti esas herramientas pues no te gusten o que quieras probar ideas nuevas por ejemplo que quieras sintetizar hardware para una Raspberry y que te digan: no para raspberry no está soportado el software, no puedes. El primer problema que esto genera es que estás atado ya de por vida al fabricante y entonces trabajar con herramientas así al final no merece la pena, ya que cualquier aplicación la haríamos antes con un microcontrolador que con una FPGA.

24. ¿Cómo ocurrió el milagro de poder hablar de una fpga libre? Un tal Clifford en el 2012 en su proyecto final de carrera dijo voy a hacer un sintetizador para FPGA, lo que pasa es que como el fabricante no le daba la información solo llego hasta la mitad. Hizo un sintetizador pero partió del Verilog y llegó solo hasta el Netlist, no puedo hacer ni emplazado en y el rutado. Digamos que hizo todas las partes de bajo nivel hasta llegar a la FPGA y claro como este hombre es un hacker, es de estas personas inquietas que no se satisfacen facilmente dijo: “pues voy a hacerle ingeniería inversa” y eligió las FPGA de Lattice el modelo ice40 para su reto. Eligió este modelo porque es el más sencillo y para empezar a hacer ingeniería inversa mejor uno pequeñito y estuvo 3 años, sacó finalmente hasta el último bit y lo publicó.

25. Entonces a partir de este acontecimiento ya podemos hablar de FPGA´s libres, aunque en realidad el chip por dentro no tenemos información como está fabricado ni de todos los ficheros fuente de cómo está hecho, definimos FPGA´s libres para las cuales tenemos todas las herramientas libres para cerrar el ciclo completo de diseño. 

26. Bueno el proyecto Icestorm es el que creó Clifford, este es un hacker y pues trabaja con Linux, las herramientas son en c y c++ y para ponerlas en marcha te las bajas del repositorio, las compilas, y vamos una cosa muy de frikis y de makers. A partir de ahí es donde han empezado los demás a completar las herramientas para intentar acercarlas más a la gente y que cada vez sea más fácil para todo el mundo. 

27. La primera herramienta qué han desarrollado es apio. Apio que le ha hecho Jesús arroyo está hecha en Python y la idea es que se basa en todas las herramientas del proyecto icestorm pero va metido en una capa que ya es multiplataforma o sea ya la puedes usar en las diferentes sistemas operativos tenemos. Está hecho para que sintetizar sea muy rápido y muy de fácil usar.  

28. Siguiente paso sería utilizarlo desde un IDE y como esto es software libre tú puedes utilizar el IDE que tú quieras, api está pensado para que tú desde cualquier aplicación lo llames internamente hagas la síntesis todos las ide´s normalmente los puedes configurar para poder llamar a las herramientas de construcción, asi que se podría configurar para eclipse, codeblocks…

(oshwdem)

29. Icestudio también creado por Jesus, y nos permite de una manera visual hacer circuitos y después pasarlo a la FPGA, y a los que os gusten más los lenguajes de descripción hardware podéis hacerlo en cualquier editor de texto.

30-32. (explicación como iniciarse en las FPGA, diapositivas)

33. Es una comunidad en la que podemos compartir conocimiento, nuestros proyectos y ayudarnos entre todos.

34. Y con todo esto lo que hemos conseguido es que al final en el patrimonio tecnológico de la humanidad tengamos un nuevo concepto que son las FPGAs libres, tenemos una primera aproximación a hacer chips libres, ahora ya lo podemos hacer dentro de este patrimonio, así que os animo a todos a que empecéis con esto. Y eso es todo, muchas gracias



