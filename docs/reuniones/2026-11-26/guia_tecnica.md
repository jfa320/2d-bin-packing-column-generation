# Guía técnica para la reunión con Marcelo

Tesina UNGS · Fabián Juárez · 26 de noviembre de 2026

Usá esta guía para reconstruir cada argumento en voz alta. Los ejemplos rotulados como didácticos se verifican a mano. Las cifras experimentales remiten a las salidas archivadas. [Informe para la reunión](informe_avances.html).

## 1. El problema, el maestro y qué significa cerrar

| Problema | Enunciado informal | Definición | Modelo básico |
|---|---|---|---|
| Set Packing | Elegir conjuntos compatibles con el mayor peso total. | Dado un universo y una familia de subconjuntos ponderados, encontrar una subfamilia disjunta de peso máximo. | Maximizar \(\sum_s c_s p_s\), con \(\sum_{s:c\in s}p_s\le1\) por elemento y \(p_s\) binaria. |
| Bin Packing | Distribuir todos los ítems en la menor cantidad de contenedores. | Dado un multiconjunto de tamaños \(d_i\) y capacidad \(B\), construir una partición de cardinalidad mínima en grupos de tamaño total a lo sumo \(B\). | Minimizar \(\sum_k y_k\), con \(\sum_k x_{ik}=1\) y \(\sum_i d_i x_{ik}\le B y_k\), \(x,y\) binarias. |
| 2D-BPP | Distribuir todos los rectángulos en la menor cantidad de bins. | Dados rectángulos y bins rectangulares, asignar y contener todos los ítems sin intersección de interiores en cada bin. La rotación depende de la variante. | Minimizar bins activos \(\sum_k y_k\). Asignar cada ítem una vez, \(x_{ik}\le y_k\). Si dos ítems se asignan al mismo bin, activar al menos una de cuatro separaciones. Por ejemplo, izquierda exige \(a_i+w_i\le a_j\). Aplicar contención. |
| MPLP | Maximizar las piezas idénticas que caben en un pallet. | Un pallet \(W\times H\), ítem \(w\times h\), dos orientaciones ortogonales, selección opcional, interiores disjuntos. | Maximizar \(\sum_j z_j\), con \(\sum_{j:c\in P_j}z_j\le1\) por celda y \(z_j\) binaria para cada ubicación admisible. |

**Guion de 40 segundos.** Una rebanada codifica un patrón de ítems con coordenadas fijas. Sus coordenadas de inicio vertical deben estar en una ventana común, aunque los rectángulos puedan sobresalir de ella dentro del pallet. El maestro elige rebanadas con restricciones por celda. Durante el bucle las variables son continuas y el pricing busca una nueva columna de costo reducido positivo. Al salir, construimos un maestro binario sobre las columnas disponibles. Una certificación LP corresponde al maestro de todas las columnas. El entero resuelto usa un subconjunto.

**Derivación.** Para \(P_s\) igual a la unión de las celdas de la columna \(s\), el RMP maximiza \(\sum_s |s|p_s\) con \(\sum_{s:c\in P_s}p_s\le1,\ p_s\ge0\). Su dual minimiza \(\sum_c\pi_c\), con \(\pi_c\ge0\) y \(\sum_{c\in P_s}\pi_c\ge |s|\) para las columnas presentes. Al extender ese dual a filas ausentes con precio cero, una columna candidata viola su restricción dual si \(r_s=|s|-\sum_{c\in P_s}\pi_c>0\). Como la geometría impide solapamientos internos, la suma por celdas se descompone en \(r_j=1-\sum_{c\in P_j}\pi_c\). El precio se toma de las filas «consItem_x_y» convertidas a claves «(x,y)».

**Justificación de la representación.** Cada patrón equivale a la suma de sus singletons en ocupación y objetivo. Todo singleton del dominio puede formar una columna. Si expandís cada \(p_s\) en esas ubicaciones, obtenés una solución del LP elemental con el mismo valor. En sentido inverso, usás las columnas singleton. Esta equivalencia concierne al maestro completo y al mismo dominio. El RMP de cada iteración puede ser más débil. El pricing exacto agrega filas de no solapamiento y binarias de ventana, con \(\sum_y s_y\le1\) y \(z_{t,a,b}\le\sum_{y:y\le b<y+h_r}s_y\). Elegir \(y=\min_j b_j\) demuestra que \(\max b-\min b<h_r\) caracteriza la ventana para un patrón no vacío admisible.

**Certificación implementada.** El RMP debe ser óptimo, de terminación normal y valor finito. El pricing principal debe usar sus duales originales. Con \(\mathrm{EPS}=10^{-9}\), se requiere un pricing óptimo con incumbente finito \(\le\mathrm{EPS}\), o una cota superior finita \(\le\mathrm{EPS}\) con estado admisible, sin error ni incumbente positivo. El caso de ninguna orientación quepa se resuelve por una prueba geométrica separada. Un incumbente positivo de un pricing interrumpido puede dar una columna nueva. Un incumbente no positivo, con cota superior positiva o ausente, deja el cierre sin probar.

**Lectura de cotas.** Si \(Z_{\rm RMP}\) tiene un óptimo, \(Z_{\rm RMP}\le Z_{\rm LP}\) para el mismo maestro. El RMP parcial puede quedar a cualquier lado del óptimo entero global. Si el LP completo se certifica, su piso da una cota entera, con el cuidado numérico correspondiente. El valor de un packing factible es cota inferior. Si faltan packing y estado entero, registrá NA. Un valor factible publicado es otra cota inferior, salvo que la fuente también pruebe su optimalidad.

Fuentes: [formulación y contratos](../../../docs/algorithm.md), [maestro y duales, MasterModelBuilder, DualExtractor y MasterSolver](../../../models/column_generation/master_problem.py), [pricing, SlaveModelBuilder y SlaveSolver](../../../models/column_generation/slave_problem.py), [orquestador, _CGProgress y orchestrator](../../../models/column_generation/column_generation_solver.py), [auditoría de equivalencia y discretización, §§7–9](../../../Results/auditoria_conceptual_mplp_20261115/informe.md).

## 2. Greedy seguido de pricing exacto

**Problema e hipótesis.** Antes, el bucle dependía de una resolución exacta cada vez que buscaba una columna. Para seguir el LP basta una columna factible de costo reducido positivo. Con esa idea se agregó un intento determinista barato sobre el mismo dominio de ubicaciones de CPLEX.

~~~text
Construir una vez el mapa (a,b,t) → celdas ocupadas de cada ubicación válida
En cada RMP con duales utilizables:
    recalcular todos los aportes con los duales originales
    si algún aporte no es finito, ir al pricing exacto
    ordenar por (-aporte, a, b, t)
    recorrer hasta el primer aporte ≤ 0
        aceptar si celdas disjuntas y amplitud de inicios y < h_r
    validar el patrón y recalcular su costo reducido
    si no vacío, nuevo por (cantidad, ocupación), y costo > EPS:
        agregar una columna y volver al maestro
    en otro caso, ejecutar pricing principal de CPLEX
~~~

La validación también devuelve el control a CPLEX si el greedy no construye una candidata admisible. Las coordenadas \((a,b)\) describen la esquina inferior izquierda, «x» la orientación normal y «y» la rotada. La clave del maestro ignora IDs y elección de ventana. Una iteración con éxito greedy incrementa el contador de aciertos y de pricing exactos evitados. Su registro tiene cero llamadas exactas y carece de estado, objetivo y cota del pricing exacto.

**Ejemplo didáctico comprobable.** Considerá cuatro ubicaciones normales \(2\times1\) en la fila \(y=0\) de un pallet \(7\times4\), con precios de celda \(0,3;\ 0,1;\ 0,1;\ 0,3;\ 0,3;\ 0,3\) en \(x=0,\dots,5\). B empieza en \(x=0\) y aporta 0,6, A en \(x=1\) aporta 0,8, C en \(x=2\) aporta 0,6 y D en \(x=4\) aporta 0,4. A se superpone con B y con C. B y C solo comparten borde y D es disjunta de las demás. Con \(h_r=1\) todos los inicios satisfacen la ventana. Greedy elige A+D, valor 1,2. B+C+D vale 1,6 y es óptimo entre estas cuatro ubicaciones. Es un subdominio didáctico y todos los aportes se pueden recalcular desde los precios dados.

**Guion de 45 segundos.** Reutilizo las huellas y calculo su costo reducido con el dual nuevo. Ordeno por aporte, acepto lo que no choca y queda en la ventana. Si obtengo una columna nueva con costo positivo, el maestro puede continuar sin pagar un MIP de pricing. El exacto entra al fallar ese filtro. Su estado o su cota, junto con el RMP óptimo, es lo que permite cerrar.

**Qué se probó.** A/B dirigidos, con semilla 1, un hilo, inicialización homogénea, pool pasivo 5/20/1 y finalización apagada. Los speedups son tiempo sin greedy dividido por tiempo con greedy en pares con cierre y entero.

| Piloto | Presupuesto | Completos por variante | Speedups apareados |
|---|---:|---:|---|
| Preliminar, 5 pares | 60 s | 4/5 | case1 1,320× · IB_004 6,165× · case18 1,876× · IB_005 8,435× |
| Definitivo, 8 pares | 1200 s | 7/8 | case1 1,347× · IB_004 6,155× · case18 1,993× · IB_005 8,386× · IB_006 2,517× · IB_007 28,038× · IIIB_007 10,533× |

IIB_001 agotó tiempo en ambos tratamientos y en ambos pilotos. En el definitivo, RMP 53 frente a 55,434, sin speedup de cierre. En los siete pares completos coincidieron LP y entero, con 14 certificados de pricing exacto. La mediana de 7,271× excluye el control trivial case1. La muestra dirigida y una sola semilla acotan la inferencia. En la campaña se mantuvo activo. El maestro pasó a dominar el costo en muchos timeouts, una observación de campañas con protocolos distintos que no aísla causalmente el efecto del greedy.

Fuentes: [GreedyPricingHeuristic](../../../models/column_generation/greedy_pricing.py), [candidate_from_values](../../../models/column_generation/solution_pool.py), [piloto preliminar](../../../Results/greedy_pilot_20261102_01/analysis.md), [definitivo y criterio de adopción](../../../Results/greedy_final_20261103_01/conclusions.md), [auditoría de certificados](../../../Results/greedy_final_20261103_01/audit.json).

## 3. Inicialización homogénea y mixta

**Problema e hipótesis.** Las semillas le dan al RMP su región inicial. Una fila adicional de costo cero en el LP final puede incluso servir al entero. Mejorar el primer valor, reducir vueltas y reducir tiempo de pared son tres resultados distintos.

~~~text
Q = sumas i·w+j·h hasta W-h, con dimensiones normalizadas
Para cada orientación:
    tomar las alturas y de su dominio discreto que admiten el rectángulo
    por cada y, barrer desde x=0
        si la ubicación es válida, colocar y avanzar el ancho
        si falta esa ubicación, avanzar una unidad
    conservar cada fila no vacía, respetando la cota de área por fila
Si mixed:
    intersectar alturas admisibles, ordenar y tomar índices floor(i·(n-1)/3), i=0..3
    para cada altura elegida, probar cantidades normales distintas:
        k=floor((W-h)/w), max(1,k-1), ceil(k/2)
    completar con floor((W-n_normal·w)/h) rotados y probar ambos órdenes
    exigir ambas orientaciones, dominio, geometría y nueva clave del maestro
    agregar hasta el límite configurado
~~~

El alto nominal \(h_r\) se calcula con la cantidad objetivo \(\lceil0,05\,N\rceil\), \(N=\lfloor WH/(wh)\rfloor\). Para cada orientación se divide por los ítems de una fila llena, se redondea hacia arriba a filas y se multiplica por su alto. Se toma el menor alto de las dos cuentas. Las alturas de inicio de semillas proceden del dominio discreto, no de múltiplos de \(h_r\). Para ítems cuadrados el dominio elimina la orientación redundante, y la inicialización mixta no agrega filas. Si \(k<1\), no hay altura común, no caben ambas orientaciones o el límite es cero, se conservan las homogéneas. Las semillas homogéneas salen de alturas únicas por orientación. El registro de nuevas columnas usa firma posicional y clave del maestro. Las mixtas se deduplican contra las semillas existentes y entre sí. El generador de grilla uniforme basado en pasos iguales al lado del ítem existe como alternativa separada y el orquestador activo no lo llama.

**Ejemplo didáctico comprobable.** Pallet \(7\times4\), ítem \(3\times2\), \(N=4,\ h_r=2,\ y=0\). Normal: \((0,0),(3,0)\), cubre hasta \(x=6,\ y=2\). Rotada: \((0,0),(2,0),(4,0)\), cubre hasta \(x=6,\ y=3\). Mixta: un normal en \((0,0)\) y dos rotados en \((3,0),(5,0)\), anchos \(3+2+2=7\) y alto máximo 3. Los intervalos horizontales de cada fila se tocan solo en bordes. Los inicios 0, 2, 3, 4 y 5 están en \(Q\), y las cotas por orientación se cumplen para cada posición. La ventana \(0\le y<2\) limita los inicios, por lo que el rotado de alto 3 sirve.

**Guion de 40 segundos.** Ambos tratamientos parten de las mismas filas de una orientación. El mixto agrega una búsqueda geométrica chica de composiciones, sin resolver otro modelo. A igual dominio, ambas estrategias tienen el mismo LP completo cuando cierran. La inicialización cambia qué duales aparecen y qué columnas se generan, por lo que puede cambiar el costo del recorrido y el entero restringido.

**Evidencia y decisión.** 30 pares de 1200 s, semilla 1, un hilo, greedy y pool pasivo 5/20/1 fijos, pricing reutilizado. Ambas completaron 13 y tuvieron 17 timeouts. Mixta mejoró el primer LP en 7/30. En los 13 completos coincidieron LP final e IP. Disminuyó iteraciones en 10/13, medianas 344 y 308, y el tiempo varió +1,06 % en la mediana de cambios apareados, con seis casos más rápidos y siete más lentos. La evidencia no identifica el costo de un maestro más grande como causa de ese resultado ni establece un efecto estadístico. Se conserva «homogeneous» por defecto y «--initialization mixed» como opción. El límite «--initial-mixed-max-columns» vale 24 por defecto. Las semillas mixtas cuentan en el pool inicial. El tope de candidatos de este procedimiento sigue siendo 24 aun al pedir más.

Fuentes: [generate_positions_xym](../../../models/common/position_generator.py), [calculate_slice_height, InitialSliceGenerator y SliceRegistry](../../../models/column_generation/orchestrator_services.py), [generate_mixed_slices](../../../models/column_generation/initialization.py), [análisis](../../../Results/initialization_1200_20261112_004407/analysis.md), [pares](../../../Results/initialization_1200_20261112_004407/pairs.csv), [protocolo](../../../Results/initialization_1200_20261112_004407/protocol.json), [auditoría](../../../Results/initialization_1200_20261112_004407/independent_audit.json).


## 4. Tres búsquedas auxiliares y una sola instancia de pricing

**Problema e hipótesis.** Las columnas que alcanzan para un buen LP pueden ser insuficientes para recombinar un packing entero de calidad. Se ensayaron, en paquete, tres cambios orientados a diversificar ese pool. Cada uno tiene un punto de entrada distinto.

| Mecanismo | Momento y operación | Condición de uso |
|---|---|---|
| Segunda fase | Tras una solución principal, guardar primero estado, incumbente, cota y, si corresponde, alternativas del pool. Agregar \(r(z)\ge r_1-10^{-8}\) y maximizar \(\sum_j z_j\) en el mismo CPLEX. | Sustituye al candidato retornado si añade ítems, respeta la cota anterior y preserva positividad estricta cuando \(r_1>\mathrm{EPS}\). El orquestador vuelve a validar y, con pool activo, también intenta conservar el principal positivo. El criterio de cierre sigue mirando la evidencia guardada. |
| Reintentos por duplicados | En el bucle, tras pricing principal positivo y sin incorporación tras intentar el lote, si el candidato es duplicado, excluir su patrón y volver a buscar. | Hasta cinco intentos y solo una alternativa nueva con \(r>\mathrm{EPS}\) permite continuar. Un fallo de búsqueda o duplicación no certifica cierre. |
| Enriquecimiento final | Rama de salida tras un objetivo principal \(\le\mathrm{EPS}\). Probar principal y refinado, exigir patrón no vacío y excluir encontrados para explorar hasta cinco más. | Añadir nuevas con \(r\ge-\mathrm{EPS}\) después de validar con precios originales. Puede ejecutarse incluso ante parada no certificada. Alimenta el pool del entero final, no el certificado ni el LP anterior. |

~~~text
RMP → greedy
  acierto: añadir una y volver al RMP
  fallback: actualizar el objetivo y resolver pricing principal
     guardar su evidencia y leer alternativas positivas si corresponde
     [segunda fase] conservar objetivo principal dentro del margen y maximizar ítems
     principal positivo → validar lote con duales originales → si añadió, repetir
                        → si sin nueva y duplicado [reintentos], intentar hasta 5
     principal ≤ EPS   → fijar estado de cierre según evidencia principal
                        → [enriquecimiento] probar patrones cercanos a cero
Salir del bucle → con presupuesto, construir el maestro binario restringido
~~~

Las dos búsquedas auxiliares pueden llamar a segunda fase si su flag está activo. Agregan cortes temporales, ajustan presupuesto y, salvo error que invalide el estado, dejan restaurados objetivo, sentido y filas originales. La rutina comprueba que vuelvan al estado esperado las filas, el número de variables, los coeficientes y el sentido del objetivo. Los arreglos temporales se retiran incluso si hay una excepción. Una restauración fallida propaga el diagnóstico y termina la sesión. El pricing base se crea como máximo una vez por corrida y solo al primer fallback. Sus variables, filas y huellas quedan fijas. En cada pricing principal se escriben todos los coeficientes de ubicación, incluso los que pasan a cero. Se aplica el presupuesto restante. Con estabilización experimental activa, la prueba de cierre requiere un pricing con el dual original. Un resultado de búsqueda auxiliar se acepta por geometría, costo recalculado con duales originales y novedad para el maestro.

**Tres ejemplos didácticos.**

1. Con ítems \(2\times1\), dos ubicaciones disjuntas en \(x=0,2\) a la misma altura y precios de celda \(0,1;0,1;0,4;0,6\), sus aportes son \(0,8\) y \(0\). La columna que solo usa la primera y la que contiene ambas valen \(0,8\). Segunda fase prefiere dos ítems y mantiene \(0,8\ge0,8-10^{-8}\).
2. En universo \(U=\{1,2,3\}\), para excluir \(A=\{1,2\}\) imponé \((1-z_1)+(1-z_2)+z_3\ge1\), equivalente a \(-z_1-z_2+z_3\ge-1\). El patrón (1,1,0) da 0 a la izquierda en la primera forma y queda excluido. Su subconjunto (1,0,0) y su superconjunto (1,1,1) dan 1 y pasan el corte. Su factibilidad geométrica se evalúa aparte.
3. Una candidata con costo reducido cero satisface con igualdad la restricción dual. Agregarla preserva el valor LP certificado si el dual sigue factible para el nuevo RMP. En el entero puede cambiar la forma de combinar columnas y completar un packing, como ilustra el caso documentado a continuación.

**Testigo geométrico archivado.** El caso de catálogo «case2» tiene pallet \(5\times5\), ítem \(3\times2\) y cota de área 4. La disposición en molinete \((0,0,3,2),(3,0,2,3),(2,3,3,2),(0,2,2,3)\), en formato \((x,y,\text{ancho},\text{alto})\), toca bordes y deja libre la celda central. El informe del algoritmo documenta una corrida mixta con LP 4 e IP 3 y un testigo admisible de costo reducido cero ausente del pool, que permite IP 4 al incorporarlo. Es una demostración de posibilidad y no una estimación de cuánto ayuda en otros casos. Para dibujarlo, la forma de la grilla valida que el óptimo es 4. La candidata testigo del informe pertenece a un estado dual concreto, que no se deduce del dibujo.

**Guion de 50 segundos.** Segunda fase busca una configuración de mayor cardinalidad con valor original casi igual. Los reintentos excluyen exactamente el patrón repetido y piden otro que sí mejore. El enriquecimiento pide patrones de costo cercano a cero antes del maestro entero. Para las tres usamos el mismo objeto de pricing y restauramos las modificaciones. Medimos el paquete con greedy y pool fijos. La calidad entera quedó igual y el tiempo subió en los 13 pares comparables, por eso las dejamos disponibles con flags separados y apagados.

**Evidencia y decisión.** Ensayo de 60 corridas, 1200 s globales, 30 pares, semilla 1, un hilo y guardia externa de 1230 s. Por variante, 13 LP clasificados históricamente como cerrados, 13 enteros y 17 timeouts sin entero. En los 13 pares con entero hubo cero mejoras y cero empeoramientos, siete empates con literatura y seis por debajo. La mediana apareada de tiempo con/sin fue 2,498 y los 13 completos tardaron más con el paquete. Las vueltas de los 13 pares fueron idénticas. En las últimas vueltas de 12 corridas activadas se incorporaron 54 columnas adicionales de enriquecimiento, sobre el total de 6660 generadas frente a 6606, sin reducir la brecha. Se registraron 65 segundas fases auxiliares, cero extras del pool y ningún reintento por duplicados. El resultado agregado carece de ablación individual. La reconstrucción de una salida original del ensayo no autoriza computar sus métricas externas ausentes. La clasificación histórica de LP no se traslada a la campaña estricta, donde IB_010 quedó sin certificado. El ensayo usó la API histórica «finalization_heuristics=True/False». En ese snapshot el CLI habilitaba con «--finalization-heuristics» y desactivaba por omisión. Hoy admite «--pricing-second-phase», «--pricing-final-enrichment», «--pricing-duplicate-retries», con formas «--no-pricing-*», todos apagados por defecto. Greedy, pool y estabilización tienen sus propios controles.

Fuentes: [SlaveSolver.refine, temporary_pricing_changes, IncrementalPricingModel](../../../models/column_generation/slave_problem.py), [SlaveCutManager](../../../models/column_generation/orchestrator_services.py), [orchestrator, rama duplicados o no positivo](../../../models/column_generation/column_generation_solver.py), [testigo case2](../../../docs/algorithm.md), [conclusiones del ensayo](../../../Results/finalization_ab_20261108_0135/conclusions.md), [pares](../../../Results/finalization_ab_20261108_0135/pairs.csv), [protocolo](../../../Results/finalization_ab_20261108_0135/protocol.json).

## 5. Cuadrantes de Marenco

**Problema e hipótesis.** Resolver un LP de configuraciones por regiones puede restringir más que permitir columnas de ubicaciones indistintas. El trabajo de Marenco desarrolla CG por cuadrantes y, en otra sección, Row + Column Generation. El piloto reproduce la generación del LP raíz de cuadrantes. No hay maestro entero, heurística primal del artículo ni árbol. El artículo informa que sus pricings pueden parecerse al problema original y ensaya otra técnica en la sección siguiente.

Sea \(M=\max(l,w)\) y \(L\times W\) el pallet, con eje \(x\) de largo \(L\). En el artículo son estrictas \(\alpha L+M<L,\ \alpha W+M<W\), que para \(\alpha=0,8\) equivalen a \(L,W>5M\). Las dos franjas de superposición de ancho \(M\) cruzan todo el pallet.

| Cuadrante | Intervalo x | Intervalo y |
|---|---|---|
| Q1 | \([0,\alpha L+M)\) | \([0,\alpha W+M)\) |
| Q2 | \([0,\alpha L+M)\) | \([\alpha W,W]\) |
| Q3 | \([\alpha L,L]\) | \([0,\alpha W+M)\) |
| Q4 | \([\alpha L,L]\) | \([\alpha W,W]\) |

Si \(x<\alpha L\), entonces \(x+\mathrm{ancho}<\alpha L+M\). Si \(x\ge\alpha L\), el ítem cae en la franja derecha si respeta el pallet. Por \(y\) se aplica el mismo razonamiento. Así cada ítem cabe íntegramente en al menos un cuadrante, aunque su esquina esté cerca del corte. Los dominios de discretización se filtran a partir de las posiciones globales. Un borde superior abierto para los puntos admite una huella semiabierta que termine justo allí.

**Dual y pricing.** Una columna \(s\) del cuadrante \(k\) es un packing contenido enteramente en esa región. El maestro maximiza \(\sum_{k,s}|s|\lambda_{ks}\) con una fila \(\sum_s\lambda_{ks}\le1\) por cuadrante y una fila global \(\sum_{k,s:p\in P(s)}\lambda_{ks}\le1\) por punto normal. \(\lambda_{ks}\ge0\), y los duales son, respectivamente, \(\sigma_k\) y \(\pi_p\), ambos no negativos. Así \(\sigma_k+\sum_{p\in P(s)}\pi_p\ge |s|\), con \(r(k,s)=|s|-\sum_{p\in P(s)}\pi_p-\sigma_k\). El MIP tipo Beasley por cuadrante usa binarias de ubicación y filas para no superponer puntos. Maximiza la suma de aportes por ubicación y descuenta \(\sigma_k\) una sola vez del valor y de la cota. Las filas globales impiden que dos patrones de cuadrantes distintos usen un punto común.

~~~text
Empezar con cuatro columnas vacías, una por cuadrante.
Mientras haya presupuesto:
    resolver el RMP incremental y exigir solución dual óptima vigente
    congelar duales y revisión del maestro
    resolver secuencialmente Q1, Q2, Q3, Q4 sobre esos mismos duales
    si la tanda completó y hay candidatas positivas nuevas:
        añadir el lote, invalidar los certificados al cambiar el RMP
    si no hay candidatas y los cuatro cuadrantes dan cotas rc ≤ EPS
        sobre esa revisión: certificar el LP
    si vence el plazo o falta evidencia utilizable: guardar RMP parcial y estado
~~~

**Ejemplo didáctico.** En pallet \(15\times15\) con ítem \(2\times1\), \(M=2\). Las líneas internas están en \(12\) y \(14\) por eje. Q1 admite normales en \((11,10)\) y \((11,11)\), que no colisionan. Con \(\pi_{(12,10)}=0,3,\ \pi_{(12,11)}=0,2,\ \sigma_1=0,4\), resto cero, el costo reducido es \(2-0,5-0,4=1,1\). Un normal de Q3 en \((12,10)\) choca con la primera ubicación en el punto global \((12,10)\). Eso comprueba por qué hace falta la restricción común.

**Guion de 45 segundos.** Los cuadrantes se solapan para que cada ítem pueda asignarse íntegro a alguna región. Cada patrón pertenece a un cuadrante y el maestro restringe cuántos se seleccionan por región y qué puntos comparten. De ahí salen dos precios duales. Se necesitan cuatro certificados compatibles con el mismo RMP. Es una descomposición con bloques que cambia maestro y pricing. Cambiar las semillas de la CG propia conserva su maestro completo.

**Evidencia y decisión.** A 60 s eran aplicables ocho de las 30 Cover. Las ocho agotaron tiempo y ninguna certificó. A 1200 s, los tres casos dirigidos IB_010, IIIB_009 e IIIB_006 tampoco certificaron, con LP parciales 49,5, 126 y 120, respectivamente. IB_010 pasó a un costo dominante de maestro y su último RMP óptimo quedó desfasado del pool. Para los otros dos, el pricing, en particular Q1, absorbió el presupuesto. Las dos pruebas sintéticas separadas cerraron LP 36 y 60. El piloto histórico usa mipgap \(10^{-4}\), semilla 202009243, hilos automáticos, una repetición, y reconstruye el MIP de cada cuadrante. El artículo ensayó una hora en una tabla de raíz con heurística primal. El NO-GO es para extender este piloto al benchmark bajo sus condiciones.

Fuentes: [Marenco, artículo, §§2–4](https://doi.org/10.1016/j.disopt.2025.100927), [geometría con intervalos exactos](../../../models/quadrant_column_generation/quadrants.py), [maestro](../../../models/quadrant_column_generation/master_problem.py), [pricing y descuento de sigma](../../../models/quadrant_column_generation/pricing_problem.py), [solve_root](../../../models/quadrant_column_generation/root_solver.py), [60 s](../../../Results/quadrant_pilot_e_20261025_60s.csv), [1200 s](../../../Results/quadrant_directed_e_20261026_1200s.csv), [controles](../../../Results/quadrant_pilot_controls_e_20261025_60s.csv).


## 6. Reutilización, pool e instrumentación

- **Maestro incremental.** El cambio entró el 4/10 (b2b4546), antes del intercambio. En octubre se instrumentó y se verificó su uso. Se conservan las filas de ocupación y se agrega por lote cada nueva variable con sus coeficientes en filas existentes o nuevas. Si la actualización falla, se reconstruye con el pool completo, incluidas las columnas de un lote parcialmente actualizado. El maestro entero final se construye aparte. El histórico de seis casos incluye IB_004 con 21,188→15,286 s, 95→71 iteraciones y LP/IP 20→20, sin desagregación de tiempos por fase ni control de la trayectoria. La campaña sí separa preparación y solve.
- **Pricing persistente.** Una actualización de objetivos evita volver a construir la geometría y las filas binarias. El ensayo del 25/10, 60 s, una medición por combinación, dio en IB_004 armado 3,391→0,195 s y total 12,602→9,745 s, con 71 iteraciones y LP/IP 20 en ambos. Para case18, armado 12,786→0,379 s y total 44,941→26,591 s, con 212 vueltas y LP/IP 50. Es el protocolo histórico, con opciones de warm start distintas. Desde d37a74a el modo normal usa un único CPLEX de pricing aun con búsquedas auxiliares, desactiva «advance», limpia el pool entre duales, reescribe el objetivo y propaga fallos de restauración o estructura.
- **Solution pool.** A es una columna. B usa hasta cinco columnas útiles totales por pricing, capacidad 20, intensidad 1, sin populate. C busca alternativas adicionales con populate acotado e intensidad 2. Revalúa candidatos con duales originales, valida geometría y deduplica por cantidad y ocupación. Un error de lectura conserva el incumbente. La evidencia del solve principal antecede a populate y a las búsquedas auxiliares. En el A/B histórico, 7/30 vs 10/30 completas y B más rápido en 6/7 pares completos equiparables. En 9 pares focalizados, B fue más rápido que C las nueve veces. A quedó como opción predeterminada de aquella decisión y B optativa. En la campaña posterior el pool pasivo quedó activo junto con greedy. Se registraron cero columnas extras de pool y cero invocaciones de extracción. Estos efectos pertenecen a protocolos distintos.
- **Estabilización dual.** La opción mezcla \(0,2\pi^{\rm actual}+0,8\pi^{\rm estabilizado\,anterior}\) sobre la unión de claves. Greedy usa los duales originales. La aceptación de columnas se controla con los originales y para certificar se requiere pricing con ellos. No se localizó un A/B controlado de esta opción. La comparación y el código predeterminado la mantienen desactivada. El ajuste de perturbación del simplex de CPLEX es otro mecanismo.

Fuentes: [maestro incremental](../../../models/column_generation/master_problem.py), [antes](../../../Results/master_rebuild_before.csv), [después](../../../Results/master_rebuild_after.csv), [comparación pricing](../../../Results/pricing_reuse_integration_20261025.json), [protocolo histórico de reutilización](../../../Results/documentation_archive_20261026_195555/docs/pricing_reuse.md), [pool A/B](../../../Results/pool_1200_ab_remaining_20261029_005724/conclusions.md), [repeticiones B/C](../../../Results/pool_1200_repeats_20261028_161621/conclusions.md), [configuración](../../../config.py).

## 7. Cómo defender la campaña y el diagnóstico

**Protocolo.** Cada modelo dispone de 1200 s de pared por instancia, con semilla 42, un hilo, Python 3.10.4 y CPLEX 22.1.1.0. El reloj de CG incluye el maestro final y carece de reserva exclusiva para el entero. La corrida principal sólo calcula LP de los comparadores. Los dos snapshots contienen el mismo manifiesto de 108 archivos con SHA-256 verificados. Las notas de los pilotos antiguos corresponden a snapshots y parámetros distintos.

**Cover.** CG certificó 12/30, PS rotado y AB 30/30 cada uno. CG mejoró el valor LP bruto de ambos en IB_003 (15 vs 16), IB_007 (35,8 vs 36), IB_008 (40,666667 vs 41), IB_009 (45 vs 46). Los pisos de CG son 15, 35, 40 y 45, respectivamente, iguales a los óptimos publicados. El packing CG de los dos casos intermedios fue 34 y 38. Hubo 13 enteros disponibles, siete iguales a literatura, seis a 1–3 piezas y 17 ausentes. IB_010 tuvo packing 50, óptimo por área, pero pricing raw 102, incumbente 0 y cota \(3,3628886\times10^{-8}>\mathrm{EPS}\). En finalización, su cota registrada fue \(1,104795144\times10^{-10}\), suficiente bajo el mismo umbral numérico. Cambiaron snapshot, configuración y corrida. La diferencia de estado por sí sola no prueba un cambio en la regla.

**HARD.** Muestra dirigida de 12, cuatro HARD II y ocho HARD III. Ocho referencias tienen óptimo verificado y cuatro HARD III solo valor factible publicado. El único cierre CG, HARD_II_001, obtuvo LP 57 como ambos comparadores, packing 55 y óptimo conocido 56. Tiempos al LP 158,66 s, 1,00 s y 0,83 s. En los restantes 11 no hubo packing CG. HARD_II_060 quedó con RMP parcial 69,063075 y LP de ambos comparadores 69. Estos tienen 69 candidatos como máximo por piso de área. El RMP no tiene ese corte entero explícito y el cociente de áreas es 69,3. Es coherente que el LP bruto de un modelo supere una cota válida del entero de otro.

**Adaptaciones.** PS rotado adapta las separaciones y contención de la formulación directa de un 2D-BPP de costo mínimo y múltiples bins a selección opcional, rotación y un solo pallet. AB conserva centro, orientación y cuatro separaciones activadas por dos bits. Pasa de factibilidad para \(k\) fijo a \(N=\lfloor WH/(wh)\rfloor\) copias seleccionables y objetivo \(\sum_i f_i\). Afloja contención de una pieza ausente en media dimensión máxima y las disyunciones con \(M_{\rm eje}(2-f_i-f_j)\). Con ambas piezas seleccionadas este término vale cero. La versión usada carece de las restricciones de ruptura de simetría de la sección 3 del original. Como hay \(N\) variables \(f_i\le1\), la cota de área es implícita. Cuando cabe una orientación, ambas relajaciones pueden asignar \(f_i=1\) a todos: PS fracciona los indicadores de separación con coordenadas iguales. En AB basta ubicar todos los centros al medio y \(q_{ij}=q_{ji}=1/2\), desactivando las separaciones por Big-M. Esto explica las cotas de área en ambas tandas.

**RMP estancado.** Ejemplo didáctico, pallet \(3\times1\), pieza \(2\times1\). Inicialmente la columna x cubre celdas 1 y 2, con objetivo 1. El dual óptimo \((1,0,0)\) da costo reducido 1 a la columna y que cubre 2 y 3. Al agregarla, la celda 2 impone \(x+y\le1\) y el objetivo sigue en 1. El dual alternativo \((0,1,0)\) ya valía 1 y sigue factible. La reducción positiva excluye al dual anterior del nuevo politopo y permite que otro óptimo mantenga el mismo valor. Cover registra mesetas y tiempos, pero carecemos de todos sus duales y aportes greedy para demostrar que éste fue el mecanismo específico.

**Qué se midió.** Timeouts de Cover: 92,58 % maestro, incluido 90,29 % de solve, y 7,37 % pricing sobre la suma de segundos del bucle. HARD: 82,47 %, incluido 80,31 % de solve, y 17,47 % pricing. IIB_008 sostuvo 89 con 551 vueltas y 551 greedy, y el intento 552 se interrumpió dentro del maestro. HARD_III_187 sostuvo 128 durante 581 vueltas y su mediana de solve pasó de 0,00894 s en las primeras 50 a 6,18272 s en las últimas 50. Cover contó 27.367 greedy en 27.380 vueltas completas y HARD 10.912 en 10.913, junto con 13 y 1 pricing exactos, respectivamente. El último exacto de HARD fue el cierre certificado.

**Perturbación de simplex.** El piloto archivado compara 0 (automático) frente a 100, confirmado por el log CPLEX. La cifra 10 del encargo quedó sin respaldo local. El replay sobre la misma secuencia de columnas ahorró 65,65 % de solve de maestro agregado en los objetivos. La integrada podía alterar la trayectoria y no obtuvo nuevos cierres ni cumplió el criterio acordado en los objetivos IIB_008/IIIB_005. Se mantuvo automático. Los controles fueron IB_008 y IIIB_006.

Fuentes: [Cover LP](../../../Results/cover_lp_1200_20261119_014322_976640/cover_lp.csv), [Cover entero](../../../Results/cover_lp_1200_20261119_014322_976640/cover_integer.csv), [protocolo Cover](../../../Results/cover_lp_1200_20261119_014322_976640/protocol.json), [HARD LP](../../../Results/hard_lp_sample_20261124/hard_lp.csv), [HARD entero](../../../Results/hard_lp_sample_20261124/hard_integer.csv), [protocolo HARD](../../../Results/hard_lp_sample_20261124/protocolo.json), [selección HARD](../../../Results/hard_lp_sample_20261124/instancias.csv), [iteraciones Cover](../../../Results/cover_lp_1200_20261119_014322_976640/cover_iterations.csv), [iteraciones HARD](../../../Results/hard_lp_sample_20261124/hard_iterations.csv), [decisión perturbación](../../../Results/piloto_cover_maestro_lp_20261122/corridas/20261123_015636_9598162/piloto/decision.json), [PS artículo](https://doi.org/10.1016/j.disopt.2005.01.002), [AB preprint](https://users.ime.usp.br/~egbirgin/publications/ab-sym.pdf).

## 8. Validación y preguntas de defensa

| Corrección | Qué mostrar a mano | Fuente |
|---|---|---|
| F1, PS rotado | \(5\times5/6\times1\). No cabe ninguna orientación y el packing vacío vale 0. Se omiten candidatos en este dominio tras validar las dimensiones. | [create_model](../../../models/comparative/pisinger_sigurd_2005_rotation.py) · [verificación](../../../Results/pisinger_rotation_empty_domain_validation.txt) |
| F2, maestro CG | \(3\times2/3\times2\). Cada celda ya implica \(p\le1\). Con cota explícita, un multiplicador de cota puede absorber todo el precio y dejar todos los duales de celda en cero. Pricing ve 1 en el patrón repetido. Sin esa cota debe sumar 1 entre celdas y devuelve 0. | [MasterSolver](../../../models/column_generation/master_problem.py) |
| F3, layout | \(2\times3/3\times2\). Al desnormalizar se intercambian ejes y dimensiones y se corrige la bandera de rotación. El único ítem queda en \((0,0)\), tamaño \(2\times3\), sin recalcular la altura con divisores inadmisibles. | [SolutionMapper](../../../models/column_generation/orchestrator_services.py) |
| F4, CG | \(5\times5/6\times1\) o \(5\times2/3\times3\). La prueba de cabida antecede a CPLEX, produce LP=IP=0, código «empty_domain», fases ausentes y sin PNG. Los solves del pricing se clasifican según el tipo real del modelo. | [validación](../../../Results/F4_validation_2026-11-17.txt) |
| F5, exacto | \(5\times5/6\times1\) entrega 0 y lista de ubicaciones vacía. Dimensiones inválidas y timeout siguen siendo estados distintos. | [solve_exact_monoitem](../../../models/comparative/exact_monoitem_solver.py) |
| AB | \(3\times3/2\times2\). El área permite dos candidatos, pero dos piezas no pueden separarse en ningún eje. Seleccionar una es factible y seleccionar cero también. | [modelo](../../../models/comparative/andrade_birgin_2013_model.py) · [regresiones](../../../tests/test_andrade_birgin.py) |

La auditoría anterior a F1–F5 registró 324 pruebas y 257 instancias de enumeración. El control posterior de AB compara 256 tuplas de lados 1 a 4 con un oráculo independiente de máscaras. El piloto posterior registró 247 pruebas y verificó geometría en sus propios layouts. Se trata de coberturas diferentes. Estas verificaciones proceden del archivo. [Auditoría inicial](../../../Results/auditoria_mplp_20261115/informe.md) · [piloto posterior](../../../Results/piloto_lp_20261119/informe.md).

| Pregunta probable | Respuesta breve |
|---|---|
| ¿Por qué el greedy no vuelve heurístico el cierre LP? | Aporta columnas factibles cuando encuentra costo positivo. Sólo el pricing principal y un RMP óptimo proporcionan evidencia de cierre. |
| ¿Por qué no se garantiza el óptimo entero? | El LP puede cerrar con un pool del que faltan columnas de costo cero necesarias para el mejor packing entero. Con \(5\times4/3\times2\) la auditoría registró LP 3, entero restringido 2 y óptimo exacto 3. |
| ¿Qué ocurre ante un timeout del pricing? | Una solución positiva y nueva sirve si hay presupuesto. Para cerrar hace falta cota superior dentro de tolerancia o pricing óptimo no positivo. Un incumbente es una cota inferior del máximo de pricing. |
| ¿Qué hace exactamente el no-good cut? | Pide una distancia de Hamming de al menos uno respecto de los bits de ubicación. Un solo agregado o una sola eliminación lo satisface. |
| ¿Por qué más columnas iniciales no siempre ayudan? | Se cambia la base inicial, los duales y la trayectoria. Un primer LP mayor o menos vueltas puede coexistir con más trabajo por solve y mayor tiempo total. El A/B solo permite afirmar el efecto observado en su muestra. |
| ¿Por qué dos familias de duales en Marenco? | Cada patrón utiliza puntos globales y un cupo de su cuadrante. Paga una vez el precio del cupo y el de cada punto cubierto. |
| ¿Por qué puede estancarse el maestro con costos positivos? | El costo positivo depende del dual actual. Otra solución dual óptima puede seguir siendo factible tras agregar la columna. |
| ¿Qué concluyo del benchmark LP? | Tengo cuatro mejoras de cota en Cover y pocos cierres de CG en HARD, frente a controles directos cuyo LP da piso de área en estas instancias. La comparación de packings enteros requiere solves MIP aparte. |

## 9. Exposición de cinco minutos

| Tiempo | Qué contar |
|---|---|
| 0:00–0:45 | Definí MPLP y dibujá una rebanada. Explicá RMP, precio de una celda y diferencia entre LP completo e IP restringido. |
| 0:45–1:35 | Mostrá greedy con A frente a B+C, ventana y exacto al fallar. Mencioná la mejora apareada en el piloto y la reutilización de maestro/pricing. |
| 1:35–2:25 | Mostrá las tres filas iniciales y el no-good cut. Explicá la decisión de dejar mixta optativa y finalización apagada. |
| 2:25–3:20 | Cubrí cierres Cover/HARD, cuatro mejoras, IB_010 y qué significa NA. Mencioná por qué PS/AB quedan en piso de área. |
| 3:20–4:10 | Mostrá tiempos de maestro y la meseta. Dibujá los cuadrantes solapados y resumí el alcance del piloto de Marenco. |
| 4:10–5:00 | Pedí una decisión sobre comparación entera, rescate periódico y cuánto profundizar en la meseta antes de escribir. |

**Preguntas que siguen abiertas.** ¿Qué tan competitivos son los packings CG frente a los MIP de PS y AB con un presupuesto equiparable? ¿Cuánto cuesta reservar tiempo o rescatar un incumbente en ejecuciones que hoy terminan sin entero? ¿Qué explica la degradación de cada solve del maestro, además de su asociación con la trayectoria y el tamaño? ¿Cuánto de los resultados se mantiene con otras semillas? ¿Qué definiciones y correcciones ya se volcaron a Overleaf? El archivo local no confirma esa última versión. La normativa de licencia y publicación queda para consulta si hay tiempo.


## 10. Mapa de evidencia para tener a mano

| Si afirmás que… | Buscá esta evidencia |
|---|---|
| El RMP elimina la cota individual redundante y el pricing usa solo duales de celda. | [maestro](../../../models/column_generation/master_problem.py), «MasterSolver.solve» y «DualExtractor». Guardas y evidencia histórica de F2 en [auditoría](../../../Results/auditoria_mplp_20261115/informe.md). |
| El greedy comparte dominio, preserva la ventana y permite omitir el MIP si funciona. | [greedy](../../../models/column_generation/greedy_pricing.py), «find_column». [pricing exacto](../../../models/column_generation/slave_problem.py), «SlaveModelBuilder._add_window_constraint». [orquestador](../../../models/column_generation/column_generation_solver.py), rama «greedy_column_added». |
| El cierre exige evidencia sobre duales originales. | [orquestador](../../../models/column_generation/column_generation_solver.py), «_CGProgress._record_pricing_evidence». [Cover JSONL](../../../Results/cover_lp_1200_20261119_014322_976640/cover_pool.jsonl), clave «IB_010». [Snapshot de finalización](../../../Results/finalization_ab_20261108_0135/source_snapshot/models/column_generation/column_generation_solver.py), misma función. |
| Tener menos vueltas no implicó menor tiempo mediano con semillas mixtas. | [pares de inicialización](../../../Results/initialization_1200_20261112_004407/pairs.csv) y [protocolo](../../../Results/initialization_1200_20261112_004407/protocol.json). El límite geométrico de 24 se explica con los tres bucles en «generate_mixed_slices». |
| El paquete de finalización agregó 54 columnas de enriquecimiento. | [resumen](../../../Results/finalization_ab_20261108_0135/runs.csv), «columns», «iterations» y contadores por búsqueda en los CSV de iteraciones de las carpetas jobs. [Ejemplo IB_010, activadas](../../../Results/finalization_ab_20261108_0135/jobs/10_IB_010_s1_on/report_iterations.csv). |
| La pérdida de cierre duro se asocia con el costo del maestro. | [fases Cover](../../../Results/cover_lp_1200_20261119_014322_976640/cover_phases.csv) y [fases HARD](../../../Results/hard_lp_sample_20261124/hard_phases.csv). Filtrar timeouts y dividir cada suma de fase por suma de «cg_time_s». Para mesetas, filtrar IIB_008 y HARD_III_187 en los CSV de iteraciones. |
| Los snapshots de ambas campañas coinciden a nivel de archivos. | [manifiesto Cover](../../../Results/cover_lp_1200_20261119_014322_976640/source_sha256.json) y [manifiesto HARD](../../../Results/hard_lp_sample_20261124/source_sha256.json). SHA-256 del manifiesto común: «61b969498bbc2857eb588dade7927f702800755cc5d2435617110958e59b960e». |
| El contraste del simplex archivado es 0 vs 100. | [plan](../../../Results/piloto_cover_maestro_lp_20261122/corridas/20261123_015636_9598162/piloto/plan.json) y [log del tratamiento](../../../Results/piloto_cover_maestro_lp_20261122/corridas/20261123_015636_9598162/piloto/steps/full_IIB_008_B.stdout.log), parámetro «CPXPARAM_Simplex_Limits_Perturbation». |
| Marenco a 1200 s cerró 0/3 con esta implementación. | [CSV del piloto](../../../Results/quadrant_directed_e_20261026_1200s.csv), [protocolo](../../../Results/quadrant_directed_e_20261026_1200s.json) y [selección](../../../Results/quadrant_directed_e_20261026_manifest.json). El historial del piloto usa «c5e98fb». |

**Comprobaciones de esta guía.** Los ejemplos de greedy e inicialización se contrastaron con los generadores locales, sin solve de CPLEX. El ejemplo por cuadrantes se contrastó con el filtro de ubicaciones y los puntos cubiertos. El corte exacto y la disposición de cuatro ítems en un 5×5 se verificaron por reemplazo binario y celdas, respectivamente. La correspondencia entre la grilla alternativa en el repositorio y la idea discutida en julio queda sin verificar. La cronología de correos y las referencias de Notion se tomaron del encargo y se contrastaron con evidencia local donde existía. El estado de Overleaf queda pendiente.
