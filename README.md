# Explorador de mercados

**Aplicación de Streamlit para explorar acciones, simular carteras y evaluar previsiones**  
Proyecto final · Python, Streamlit y scikit-learn

El explorador reúne fichas de acciones, un simulador de cartera y un panel de evaluación. La pregunta central del proyecto fue cuánto aporta una red neuronal frente a tomar el último cierre observado como previsión.

[Ver la ficha en el portfolio](https://francescoliver.github.io/mercados.html) · [Solicitar una demo por LinkedIn](https://www.linkedin.com/in/francescolivercalero/)

## Resultados de la prueba histórica

MAE medio de los retornos en **puntos porcentuales**. Un valor menor indica menos error. La prueba compara 35 acciones del IBEX 35 en 134 fechas y 10 acciones de la beta del S&P 500 en 107 fechas.

| Horizonte | IBEX 35 · red | IBEX 35 · último cierre | S&P 500 beta · red | S&P 500 beta · último cierre |
| ---: | ---: | ---: | ---: | ---: |
| 1 sesión | 1,252 | **1,232** | 1,717 | **1,710** |
| 5 sesiones | 2,804 | **2,686** | 3,879 | **3,878** |
| 10 sesiones | 4,138 | **3,841** | 5,271 | **5,217** |
| 20 sesiones | 5,819 | **5,502** | 7,146 | **6,999** |

El último cierre tuvo menor MAE en los cuatro horizontes de ambos mercados. En la beta del S&P 500 a cinco sesiones, la diferencia fue de aproximadamente **0,001 puntos porcentuales**. Estos resultados sirven para decidir qué mostrar junto a cada escenario y por qué conviene incluir una referencia sencilla.

## Vista previa de Streamlit

[![Prototipo inicial del explorador de mercados en Streamlit](https://francescoliver.github.io/assets/prototipo-ibex.jpg)](https://francescoliver.github.io/mercados.html#dashboard)

La captura muestra el prototipo inicial con datos simulados. La tabla resume la evaluación histórica del proyecto.

## Cómo se construyó

1. **Series temporales.** Preparé los cierres diarios y calculé retornos para horizontes de 1 a 20 sesiones.
2. **Validación temporal.** Separé entrenamiento y prueba por fecha. Evalué los modelos con fechas de partida comunes dentro de cada mercado.
3. **Comparación.** Entrené una red por activo y horizonte. Comparé el retorno estimado con una referencia de retorno del 0 %, equivalente a mantener el último cierre. Calculé el error sobre los retornos observados en prueba.
4. **Aplicación.** Integré los históricos, las previsiones y los errores en Streamlit. El simulador permite asignar importes a distintos activos y ver el valor estimado de la cartera. Admite acciones fraccionarias y excluye comisiones, impuestos y dividendos.

## Acceso a la demo

La publicación de la aplicación está en preparación. La demo está disponible bajo demanda. [Solicitar acceso por LinkedIn](https://www.linkedin.com/in/francescolivercalero/)

[Descargar los resultados por mercado y horizonte (CSV)](archivos/resultados-mercados.csv)
