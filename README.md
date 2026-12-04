### 📈 Forecasting de conversiones y medición del impacto de pautas digitales

#### 🎯 Contexto del problema de negocio
En entornos digitales volátiles, la falta de visibilidad sobre el rendimiento real de cada pauta lleva a tomar decisiones tácticas intuitivas y dificulta anticipar el volumen de prospectos calificados (leads), provocando desajustes entre la demanda generada y la capacidad operativa del equipo comercial. 

A partir del histórico de campañas digitales, este proyecto combina un diagnóstico de impacto neto por dimensión (canal, tipo de campaña, etc.) con un pronóstico de conversiones a corto y mediano plazo (7 a 30 días). El objetivo es dotar a Marketing y Ventas de una herramienta para detectar desviaciones de metas a tiempo, dimensionar la atención comercial y optimizar la eficiencia de adquisición (CVR, CPA y CPC).
 
---

#### 💡 Hallazgos clave (insights): Causalidades del hoy
Se desmitificó las correlaciones superficiales del rendimiento publicitario mediante un desglose secuencial, revelando dos dinámicas críticas sobre el comportamiento del mercado:
- **Homogeneidad estacional absoluta**: La variación en el volumen de conversiones entre el mejor día de la semana (Lunes) y el peor (Fin de semana) es de apenas un 1.2%, demostrando que la demanda de leads es lineal y el consumidor digital reacciona con la misma consistencia de lunes a domingo.
- **Predominancia de estímulos inmediatos (ruido operativo)**: Al aislar la estacionalidad semanal, la volatilidad diaria de la serie responde de forma directa a las configuraciones tácticas del día (canales y presupuestos activos), confirmando que el ecosistema no se mueve por inercia temporal pasada, sino por los impactos presupuestarios del presente.

---

#### 🛠️ Enfoque técnico y modelado
Para resolver la opacidad analítica de las pautas sin caer en el sobreajuste que provocan los modelos de cajas negras en series de tiempo cortas, se implementó un flujo econométrico paramétrico estructurado:
- **Ingeniería de variables por intensidad (matriz exógena)**: Se transformaron más de 200,000 registros transaccionales en una serie diaria unificada de 365 días mediante un pivoteo de agregación. Las dimensiones categóricas se ponderaron según el volumen de clics diarios, permitiendo al modelo aislar el tiempo y evaluar el impacto neto de cada estímulo operativo.
- **Parametrización SARIMAX(1, 0, 1) y parsimonia**: Respaldado por un Test de Dickey-Fuller contundente que confirmó estacionariedad nativa y funciones ACF/PACF de memoria corta, se configuró una estructura autorregresiva de medias móviles ligera. Este enfoque lineal protege el ecosistema contra el overfitting y garantiza que el peso de la predicción recaiga en la combinación de pautas del día.
- **Eficiencia operativa de alta precisión**: El modelo demostró una alta precisión con un Error Porcentual Absoluto Medio (MAPE) de apenas 1.58% y un Error Absoluto Medio (MAE) de solo 378 conversiones diarias. El Coeficiente de Determinación (R² = 0.51) valida que el modelo explica más de la mitad de la varianza pura del mercado publicitario, ofreciendo un comportamiento de suavizado controlado óptimo para planeación financiera.

---

#### 🚀 Solución analítica: Proyector de conversiones
El resultado final es una herramienta interactiva que funciona como un centro de control ejecutivo que audita el pasado y simula el futuro a través de tres capacidades estratégicas:
- **Auditoría de atribución neta (mix de medios)**: Traduce los coeficientes estadísticos en un gráfico interactivo de impacto marginal, se revela el peso real de cada variable aislando factores externos y permitiendo identificar de inmediato los verdaderos motores de conversión del negocio.
- **Desmitificación de canales**: Detecta qué componentes no están moviendo la aguja (como se demostró estadísticamente con el caso de YouTube). Esto permite al equipo redefinir la estrategia de estos canales hacia objetivos de branding o asistencia en el embudo superior, deteniendo la asignación intuitiva de presupuestos de performance.
- **Simulación de horizontes futuros dinámicos**: Estima el volumen de leads totales bajo escenarios estables de pauta, el gráfico de tendencia futura se complementa con tres tarjetas de control financiero (CPA, CVR y CPC Medios Proyectados), permitiendo a la dirección previsualizar si el escenario simulado mantendrá la eficiencia de costos antes de arriesgar capital en el mercado real.

---

#### 📌 Propósito: Impacto estratégico
- **Planificación operativa y control de metas (Pacing):** Su implementación en el flujo de análisis comercial, funciona como un centro de monitoreo que proyecta el volumen esperado de leads (7 a 30 días) para dimensionar la capacidad de atención del equipo de Ventas y detectar desviaciones en las cuotas antes de cerrar el mes. Reemplaza las decisiones intuitivas por evidencia estadística sobre el rendimiento neto de cada canal, campaña, empresa y ubicación, lo que permite ajustar tácticamente la pauta hacia los segmentos de mayor conversión, controlando el Costo por Adquisición (CPA) y maximizando la Tasa de Conversión (CVR) con el mismo presupuesto operativo.

