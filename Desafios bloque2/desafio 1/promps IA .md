# Explicame el caso Caso real: Best Consulting (Kirkland, Washington, EE. UU.)

```
Qué pasó

Neal Underwood, director de informática de Best Consulting, estaba revisando las licencias de la empresa cuando un empleado al que acababan de despedir llamó a la línea antipiratería de la BSA (Business Software Alliance, la asociación de fabricantes como Microsoft o Adobe que persigue el uso de software sin licencia).
computerworld

La auditoría encontró 120 licencias de Microsoft Windows y Office que faltaban, en una red de 1.100 ordenadores.
computerworld

Qué consecuencias tuvo

Económicas: tras meses de disputa legal, la empresa cerró un acuerdo con la BSA en octubre de 2000 y pagó 300.000 dólares de multa. Además tuvo que comprar las licencias que le faltaban.
computerworld
De imagen: la noticia del acuerdo salió en periódicos y radios locales, y según el artículo los beneficios de la empresa se resintieron al año siguiente.
computerworld
Internas: Underwood contó que desde entonces la dirección se tomó muy en serio las licencias. También avisó de que no cumplirlas "has the potential to put you out of business" ("te puede llevar a cerrar el negocio").
computerworld

Por qué ocurrió

El artículo no dice por qué faltaban esas licencias en concreto. Lo que sí se puede sacar del caso son los fallos que llevaron a la sanción:
computerworld

Falta de control del software instalado. Con 1.100 equipos, la empresa no sabía con exactitud cuántas copias de Windows y Office tenía instaladas ni cuántas había pagado. Ese desfase de 120 licencias es justo lo que busca una auditoría.
Llegaron tarde. Estaban revisando las licencias por su cuenta, pero la denuncia llegó antes de que corrigieran el problema. Si hubieran hecho la revisión antes y comprado lo que faltaba, no habría habido multa.
Un exempleado conocía el problema. Alguien de dentro sabía que había software sin licencia y, al irse de la empresa, lo denunció. La BSA vive en gran parte de este tipo de denuncias.
La multa es mucho más cara que la licencia. Comprar esas 120 licencias a tiempo habría costado bastante menos que 300.000 dólares más los abogados y el daño a la reputación.

Lección para nuestra empresa: el riesgo no está en piratear a propósito, sino en no saber qué tenemos instalado. Hay que tener un inventario actualizado y que coincida con las licencias compradas antes de que llegue la carta.
```

# compara las condiciones de desarrollo de un programa propietario y otro libre u open source.

```
B) Comparación de licencias: Oracle JDK frente a OpenJDK

Para programar en Java hace falta un JDK. Hay dos opciones: el Oracle JDK, que es propietario, y el OpenJDK, que es libre.

El OpenJDK tiene la licencia GPLv2 con Classpath Exception. Es gratis para cualquier uso, también en empresas, y los programas que hagamos con él no tienen que ser de código abierto.

El Oracle JDK solo es gratis durante un tiempo, con la licencia NFTC. Después pasa a la licencia OTN y, si una empresa lo usa en producción, tiene que pagar la Java SE Universal Subscription. Desde 2023 esa suscripción se cobra por empleado. Por ejemplo, desde octubre de 2026 las actualizaciones de Java 21 ya son de pago para las empresas.

La cláusula que más me sorprendería está en la lista de precios oficial de Oracle, en la definición de "Employee":

"(PEGA AQUÍ LA CLÁUSULA COMPLETA DEL PDF OFICIAL)"

Me sorprende porque se paga por todos los empleados de la empresa, aunque no usen Java, e incluso por los trabajadores de contratistas y consultores externos. Si en una empresa de 1.000 personas solo 5 programadores usan el Oracle JDK, hay que pagar por las 1.000. Como administrador, tendría que controlar muy bien qué JDK instala cada desarrollador, porque un solo error podría salir muy caro. Por eso, para una empresa, OpenJDK es la opción más segura.
```

# Que es una licencia OTN

```
La licencia OTN (Oracle Technology Network) es la licencia de Oracle para Java que permite usar el Oracle JDK gratis solo en uso personal y para desarrollar, probar o hacer demostraciones. Si una empresa lo usa en producción, es decir, en sus programas reales de trabajo, tiene que pagar una suscripción a Oracle.
```
