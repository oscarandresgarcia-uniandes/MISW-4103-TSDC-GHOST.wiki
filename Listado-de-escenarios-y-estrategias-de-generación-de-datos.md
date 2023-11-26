
| # | ESCENARIOS DE PRUEBA | ESTRATEGIA | HERRAMIENTA | HERRAMIENTA GENERACIÓN |
| -- | -- | -- | -- | -- |
1 | Editar el branding del sitio - exitoso | Escenario aleatorio | Cypress | Faker
2 | Crear post (Draft) - exitoso | Escenario aleatorio | Cypress | Faker
3 | Crear post (Publish) - exitoso | Escenario aleatorio | Cypress | Faker
4 | Crear post (Scheduled) - exitoso | Escenario aleatorio | Cypress | Faker
5 | Editar Post - exitoso | Escenario aleatorio | Cypress | Faker
6 | Eliminar Post exitoso | Escenario aleatorio | Cypress | Faker
7 | Crear usuario exitoso | Escenario aleatorio | Cypress | Faker
8 | Buscar y editar usuario (Member) exitoso | Escenario aleatorio | Cypress | Faker
9 | Eliminar usuario (Member) exitoso | Escenario aleatorio | Cypress | Faker
10 | Crear tag exitoso | Escenario aleatorio | Cypress | Faker
11 | Crear tag campos inválidos | Escenario aleatorio | Cypress | Faker
12 | Eliminar tag exitoso | Escenario aleatorio | Cypress | Faker
13 | Asociar un tag a un nuevo post - exitoso | Escenario aleatorio | Cypress | Faker
14 | Crear página exitosa (Draft) | Escenario aleatorio | Cypress | Faker
15 | Crear página exitosa (Publish) | Escenario aleatorio | Cypress | Faker
16 | Crear página exitosa (Scheduled) | Escenario aleatorio | Cypress | Faker
17 | Regresar página a estado Draft(Unpublish) | Escenario aleatorio | Cypress | Faker
18 | Editar una página(Draft) | Escenario aleatorio | Cypress | Faker
19 | Eliminar una página - exitoso | Escenario aleatorio | Cypress | Faker
20 | Asociar un tag a un nuevo page - exitoso | Escenario aleatorio | Cypress | Faker
21 | Crear post sin datos | Pool de datos a-priori | Cypress | Mockaroo - static JSON
22 | Crear post con límites frontera en título | Pool de datos a-priori | Cypress | Mockaroo - static JSON
23 | Crear post con límites frontera en excerpt | Pool de datos a-priori | Cypress | Mockaroo - static JSON
24 | Crear post Scheduled fecha inválida | Pool de datos a-priori | Cypress | Mockaroo - static JSON
25 | Editar post sin datos | Pool de datos a-priori | Cypress | Mockaroo - static JSON
26 | Editar post con límites frontera en título | Pool de datos a-priori | Cypress | Mockaroo - static JSON
27 | Editar post con límites frontera en excerpt | Pool de datos a-priori | Cypress | Mockaroo - static JSON
28 | Crear usuario (Member) sin datos | Pool de datos a-priori | Cypress | Mockaroo - static JSON
29 | Crear usuario (Member) datos inválidos | Pool de datos a-priori | Cypress | Mockaroo - static JSON
30 | Crear usuario (Member) con límites frontera en nombre | Pool de datos a-priori | Cypress | Mockaroo - static JSON
31 | Crear tag excediendo limite frontera en el título | Pool de datos a-priori | Cypress | Mockaroo - static JSON
32 | Crear página featured | Pool de datos a-priori | Cypress | Mockaroo - static JSON
33 | Crear página con límite de frontera en el contenido | Pool de datos a-priori | Cypress | Mockaroo - static JSON
34 | Crear página Scheduled fecha futura | Pool de datos a-priori | Cypress | Mockaroo - static JSON
35 | Crear página Scheduled fecha pasada | Pool de datos a-priori | Cypress | Mockaroo - static JSON
36 | Editar página con límites de frontera título | Pool de datos a-priori | Cypress | Mockaroo - static JSON
37 | Editar el branding del sitio exitoso | Pool de datos a-priori | Cypress | Mockaroo - static JSON
38 | Crear post exitoso (Draft) | Pool de datos a-priori | Cypress | Mockaroo - static JSON
39 | Crear post exitoso (Publish) | Pool de datos a-priori | Cypress | Mockaroo - static JSON
40 | Crear post exitoso (Scheduled) | Pool de datos a-priori | Cypress | Mockaroo - static JSON
41 | Editar Post con imagen - exitoso | Pool de datos a-priori | Cypress | Mockaroo - API
42 | Editar Post con imagen en formato inválido | Pool de datos a-priori | Cypress | Mockaroo - API
43 | Crear usuario (Member) con límites frontera en email | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
44 | Crear usuario (Member) con límites frontera en notas | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
45 | Editar título del site con límites frontera | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
46 | Crear un post (Featured) -exitoso | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
47 | Crear tag con color hexagesimal con mas de 6 caractéres | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
48 | Crear Tag con color no hexagesimal | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
49 | Crear tag - internal tag y buscar en el listado filtrando por internal tag | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
50 | Crear tag - con limite de frontera en slug | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
51 | Crear página con título y elemento de botón - exitosa | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
52 | Crear página con título elemento de botón texto con limite de frontera | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
53 | Crear página con título y elemento de callout - exitosa | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
54 | Crear Tag con titulo, descriipción, imagen png con fondo transparente - exitosa | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
55 | Crear página con botón y url no válida | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
56 | Crear Tag con canonical URL - exitoso | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
57 | Crear Tag con canonical URL con formato de URL inválido | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
58 | Crear página con nombre, descripción y slug con código malicioso removido en la creación | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
59 | Crear página con nombre con código malicioso y verificar que se sanitize en el listado de tags | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
60 | Crear página con título y elemento header - exitoso | Pool de datos (pseudo) aleatorio dinámico | Cypress | Mockaroo - API
61 | Generación de nuevo usuario incluyendo información de nombre y dirección de correo electrónico en el formato adecuado. | Escenario aleatorio | Kraken |  
62 | Creación de miembro con nombre en formato correcto y correo en formato incorrecto | Escenario aleatorio | Kraken |  
63 | Edición de miembro con datos de nombre y correo en formato correcto | Escenario aleatorio | Kraken |  
61 | Edición de miembro con nombre en formato correcto y correo en formato incorrecto | Escenario aleatorio | Kraken |  
62 | Agregar una ubicación en formato inválido al editar un usuario | Escenario aleatorio | Kraken |  
63 | Agregar un nombre en formato inválido al editar un usuario | Escenario aleatorio | Kraken |  
64 | Agregar un email en formato inválido al editar un usuario | Escenario aleatorio | Kraken |  
65 | Agregar un perfil de facebook en formato inválido al editar un usuario | Escenario aleatorio | Kraken |  
66 | Agregar un perfil de twitter en formato inválido al editar un usuario | Escenario aleatorio | Kraken |  
67 | Agregar un sitio web en formato inválido al editar un usuario | Escenario aleatorio | Kraken |  
68 | Creación de una integración nueva desde el menú de settings | Escenario aleatorio | Kraken |  
69 | Edición del campo nombre de una integración existente | Escenario aleatorio | Kraken |  
70 | Creación de un Post programado | Escenario aleatorio | Kraken |  
71 | Edición del campo excerpt de una página existente | Escenario aleatorio | Kraken |  
72 | Creación de Post con hora de publicación en formato inválido | Escenario aleatorio | Kraken |  
73 | Creación de Post con fecha de publicación anterior al día actual | Escenario aleatorio | Kraken |  
74 | Edición del campo date con una fecha inválida | Escenario aleatorio | Kraken |  
75 | Edición del campo time con una hora inválida | Escenario aleatorio | Kraken |  
76 | Edición del campo url con un formato inválido | Escenario aleatorio | Kraken |  
77 | Creación de una integración nueva desde el menú de settings | Pool de datos (pseudo) aleatorio dinámico | Kraken |  
78 | Creación de integración con el campo de nombre mayor a 191 caracteres | Pool de datos (pseudo) aleatorio dinámico | Kraken |  
79 | Creación de un Post programado | Pool de datos (pseudo) aleatorio dinámico | Kraken |  
80 | Creación de Post con fecha de publicación anterior al día actual | Pool de datos (pseudo) aleatorio dinámico | Kraken |  
81 | Creación de Post con el campo de title mayor a 255 caracteres | Pool de datos (pseudo) aleatorio dinámico | Kraken |  
82 | Edición del campo nombre de una integración existente | Pool de datos (pseudo) aleatorio dinámico | Kraken |  
83 | Edición del nombre de una integración existente con campo nombre mayor a 191 caracteres | Pool de datos (pseudo) aleatorio dinámico | Kraken |  
84 | Edición del campo excerpt de una página existente | Pool de datos (pseudo) aleatorio dinámico | Kraken |  
85 | Creación de integración con el campo de nombre mayor a 191 caracteres | Pool de datos a-priori | Kraken |  
86 | Creación de un miembro ingresando caracteres inválidos en todos los campos | Pool de datos a-priori | Kraken |  
87 | Creación de miembro con nombre en formato correcto y correo en formato incorrecto | Pool de datos a-priori | Kraken |  
88 | Creación de un miembro dejando los campos Email y Name vacios | Pool de datos a-priori | Kraken |  
89 | Creación de un Post programado | Pool de datos a-priori | Kraken |  
90 | Creación de Post con fecha de publicación anterior al día actual | Pool de datos a-priori | Kraken |  
91 | Creación de Post con el campo de title mayor a 255 caracteres | Pool de datos a-priori | Kraken |  
92 | Edición del campo nombre de una integración existente | Pool de datos a-priori | Kraken |  
93 | Edición del nombre de una integración existente con campo nombre mayor a 191 caracteres | Pool de datos a-priori | Kraken |  
94 | Edición del nombre de una integración existente con campo nombre vacío | Pool de datos a-priori | Kraken |  
95 | Edición de miembro ingresando caracteres inválidos en todos los campos | Pool de datos a-priori | Kraken |  
96 | Edición de miembro ingresando mas de 500 char en campo Note (frontera) | Pool de datos a-priori | Kraken |  
97 | Edición de miembro con datos de nombre y correo en formato correcto | Pool de datos a-priori | Kraken |  
98 | Edición de miembro con nombre en formato incorrecto y correo en formato correcto | Pool de datos a-priori | Kraken |  
99 | Edición de miembro con nombre en formato correcto y correo en formato incorrecto | Pool de datos a-priori | Kraken |  
100 | Edición del campo excerpt de una página existente | Pool de datos a-priori | Kraken |  
101 | Edición del campo excerpt con más de 300 caracteres de una página existente | Pool de datos a-priori | Kraken |  
102 | Edición del campo date con una fecha inválida | Pool de datos a-priori | Kraken |  
103 | Agregar locacion y nombre en formato válido al editar un usuario | Pool de datos a-priori | Kraken |  
104 | Agregar un nombre con mas de 100 char (frontera) al editar un usuario | Pool de datos a-priori | Kraken |  
105 | Agregar un email con mas de 50 char (frontera) al editar un usuario | Pool de datos a-priori | Kraken |  
106 | Agregar una ubicación con mas de 40 char al editar un usuario | Pool de datos a-priori | Kraken |  
107 | En el campo Bio, agregar mas de 200 char al editar un usuario | Pool de datos a-priori | Kraken |  
108 | Agregar un nombre en formato inválido al editar un usuario | Pool de datos a-priori | Kraken |  
109 | Agregar un email en formato inválido al editar un usuario | Pool de datos a-priori | Kraken |  
110 | Agregar una ubicación en formato inválido al editar un usuario | Pool de datos a-priori | Kraken |  
111 |   | Pool de datos a-priori | Kraken |  
112 |   | Pool de datos a-priori | Kraken |  
113 |   | Pool de datos a-priori | Kraken |  
114 |   | Pool de datos a-priori | Kraken |  
115 |   | Pool de datos a-priori | Kraken |  
116 |   | Pool de datos a-priori | Kraken |  
117 |   | Pool de datos a-priori | Kraken |  
118 |   | Pool de datos a-priori | Kraken |  
119 |   | Pool de datos a-priori | Kraken |  
120 |   | Pool de datos a-priori | Kraken |  

