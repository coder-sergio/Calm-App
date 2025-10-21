# CalmApp  
“Encuentra calma, equilibrio y bienestar en cada momento.”  

---

##  Descripción  
**CalmApp** es una aplicación web centrada en el bienestar mental y emocional, diseñada para ofrecer una experiencia relajante, interactiva y personalizada.  
A través de frases motivacionales, música ambiental, un modo oscuro elegante y una tortuguita amigable llamada **Alma**, los usuarios pueden disfrutar de un entorno digital pensado para la calma, la reflexión y el autocuidado.

---

##  Características principales  

###  Sección de bienvenida (Hero)  
Pantalla principal con frases motivacionales aleatorias que inspiran y cambian cada vez que ingresas.

### Alma – Chatbot conversacional  
Un personaje interactivo y empático que conversa contigo sobre tu estado emocional, ofreciendo apoyo y acompañamiento.  
*(Puede conectarse con Dialogflow o la API de OpenAI).*



### Música de fondo  
Melodías relajantes que puedes pausar o reanudar con un control visual atractivo.

### Diseño responsive  
Totalmente adaptable a dispositivos móviles, tablets y pantallas grandes.

###  Animaciones AOS (Animate On Scroll)  
Transiciones suaves y naturales al desplazarte por la página.

### Efectos Glass y degradados suaves  
Estilo visual moderno que combina transparencia, luz y profundidad.

---

## Tecnologías utilizadas  

| Categoría | Tecnologías |
|------------|--------------|
| **Frontend** | HTML5, CSS3, JavaScript (Vanilla) |
| **Diseño visual** | Flexbox, Grid, AOS.js, efectos Glassmorphism |
| **Interactividad** | Dialogflow / OpenAI API (para el chatbot Alma) |
| **Multimedia** | Controlador de audio con HTMLAudioElement |
| **Optimización** | Media Queries, carga diferida y estructura semántica |
| **Control de versiones** | Git y GitHub |

---

##  Estructura del proyecto  

CalmApp/
├── index.html
├── style/
│ └── main.css
├── js/
│ ├── app.js
│ ├── frases.js
│ ├── chatbot.js
│ ├── music.js
│ └── ui.js
├── assets/
│ ├── images/
│ ├── music/
│ └── icons/
└── README.md


---

##  Filosofía del diseño  
**CalmApp** fue creada bajo los principios del diseño emocional y minimalista, buscando que cada elemento contribuya a la paz interior del usuario.  
Nada sobra, nada distrae. Todo en la interfaz —colores, animaciones, tipografía y sonido— está pensado para generar una sensación de calma, serenidad y armonía visual.

---

##  Chatbot Alma  
**Alma** es una tortuguita virtual amigable que guía, escucha y conversa contigo.  
Puede responder preguntas básicas, dar frases motivacionales o incluso integrarse con **Dialogflow** o **GPT-3.5 / GPT-4** para mantener conversaciones naturales y empáticas.

### Funciones principales  
- Apertura de cuadro de diálogo con animación.  
- Respuestas dinámicas.  
- Mensajes personalizados.  
- Modo conversacional y visual relajante.

---

## Instalación y uso  

1. Clona el repositorio:  
   ```bash
   git clone https://github.com/coder-sergio/CalmApp.git

2. despues instala:  
   ```bash
   npm i
   npm run start
   npm run start:api
