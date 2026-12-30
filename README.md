# Explorador de mercados

[Ver ficha en el portfolio](https://francescoliver.github.io/mercados.html)

Aplicación Streamlit para explorar acciones del IBEX 35 y S&P 500, simular carteras y comparar el error de los modelos.

## Pregunta de negocio

¿Cuánto aporta una red neuronal frente a repetir el último cierre?

El proyecto reúne un explorador de empresas, un simulador de cartera y un panel de resultados. La beta de S&P 500 trabaja con una selección de diez acciones y una cartera independiente en USD.

## Método

1. Preparar cierres diarios y horizontes de 1 a 20 sesiones.
2. Separar entrenamiento y prueba por fechas. Comparar activos sobre fechas de partida comunes dentro de cada mercado.
3. Entrenar una red por activo y horizonte. Medir su error en retornos frente a proyectar un retorno del 0 %.

## Resultados

A cinco sesiones, la red obtuvo 2,80 puntos porcentuales de MAE medio en el IBEX 35 frente a 2,69 de repetir el último cierre. La referencia obtuvo menor MAE en los cuatro horizontes mostrados.

## Aplicación y alcance

Para presentar una previsión, mostraría el error histórico junto al escenario. La simulación ilustra escenarios con acciones fraccionarias y excluye comisiones, impuestos y dividendos.

## Archivos

- [Resultados por horizonte](archivos/resultados-mercados.csv)

La publicación de la aplicación está en preparación. Demo disponible bajo demanda a través de [LinkedIn](https://www.linkedin.com/in/francescolivercalero/).
