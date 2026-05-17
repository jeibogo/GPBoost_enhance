```mermaid

flowchart TD
    Start([Inicio del Proceso]) --> Node1

    subgraph Bloque_1 [1. Preparación de Datos]
        Node1["Simulación de Coordenadas Espaciales<br/>• Entrenamiento: n = 200 aleatorios<br/>• Prueba: nx = 50 en grid (2500 puntos)"]
        Node2["Cálculo de Matriz de Distancias D<br/>• Norma Euclidiana inter-pares<br/>• Dimensión: 2700 x 2700"]
        Node3["Simulación de Efectos Espaciales<br/>• Covarianza Exponencial (rho, sigma)<br/>• Inyección de Jitter y Cholesky"]
    end

    subgraph Bloque_2 [2. Formulación de Variables]
        Node4["Definición de Efectos Fijos X<br/>• Variables predictoras<br/>• Función Senoidal no lineal"]
        Node5["Construcción del Vector Respuesta y<br/>• Ecuación: y = FX + b + error<br/>• Ruido Blanco integrado"]
        DataIn[("Vector Objetivo y<br/>& Matriz de Datos X")]
    end

    subgraph Bloque_3 [3. Configuración GPBoost]
        Node6["Inicialización de Componentes<br/>• gpb.GPModel (Mapeo espacial)<br/>• gpb.Dataset (Estructura LightGBM)"]
    end

    subgraph Bloque_4 [4. Afinamiento Exhaustivo Enhanced]
        Node7["Configuración del Grid Search<br/>• Parámetros fijos (num_leaves = 31)<br/>• Rango original (learning_rate, depth, min_data)"]
        Node8["CAPA DE MEJORA: Regularización L2<br/>• Adición de lambda_l2 al param_grid<br/>• Castigo aditivo a la complejidad"]
        Node9["Validación Cruzada Integrada<br/>• Búsqueda exhaustiva (nfold = 4)<br/>• Early Stopping = 5 rondas"]
    end

    subgraph Bloque_5 [5. Evaluación y Selección]
        Node10["Extracción del Modelo Óptimo<br/>• Selección de mejores parámetros<br/>• Análisis de convergencia iterativa"]
        End([Fin: Reportar Resultados])
    end

    %% Conexiones entre bloques
    Node1 --> Node2
    Node2 --> Node3
    Node3 --> Node4
    Node4 --> Node5
    Node5 --> DataIn
    DataIn --> Node6
    Node6 --> Node7
    Node7 --> Node8
    Node8 --> Node9
    Node9 --> Node10
    Node10 --> End

    %% Definición de Estilos (Clases)
    classDef estiloInicio fill:#1D3557,stroke:#457B9D,stroke-width:2px,color:#F1FAEE,font-weight:bold;
    classDef estiloPasos fill:#F1FAEE,stroke:#1D3557,stroke-width:1.5px,color:#1D3557;
    classDef estiloDatos fill:#A8DADC,stroke:#457B9D,stroke-width:1.5px,color:#1D3557;
    classDef estiloMejora fill:#E63946,stroke:#1D3557,stroke-width:2px,color:#FFFFFF,font-weight:bold;

    %% Asignación de Estilos a los Nodos al Final (Evita Errores de Parseo)
    class Start,End estiloInicio;
    class Node1,Node2,Node3,Node4,Node5,Node6,Node7,Node9,Node10 estiloPasos;
    class DataIn estiloDatos;
    class Node8 estiloMejora;
