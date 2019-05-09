# ASINCRONISMO EN JS ! 

* `Promise `es un “tipo”, un constructor (tambien una funcion pero no importa en este ejemplo)
* `fetch` es una funcion que devuelve una promise
* `Async `await es una abstraccion que usa promises por atras

Basicamente, no podes comparar `fetch` con async-await o promises por que son cosas diferentes
Como async-await funciona con promises debajo, es algo asi como una simplificacion para implementar
Con Promises podes hacer todo lo que hace async await pero con async await no podes hacer todo lo que hace promises
Como `race`. Con async-await podes correr cosas en paralelo pero es mas explicito con promises 

EJ

`Promise.resolve(10).then(result => console.log(result)) // 10`
`Promise.reject(10).catch(err => console.log(err)) // 10`

`async function get10() {`
  `const result = await Promise.resolve(10);`
  `console.log(result) // 10`
`}`

`async function fail10() {`
  `try {`
    `await Promise.reject(10)`
  `} catch (e) {`
    `console.log(e) // 10`
  `}`
`}`

`async function fetch10() {`
  `const result = await fetch('...') // supongamos que este fetch devuelve 10`
  `console.log(result) // 10`
`}`

`function fetch10() {`
  `fetch('...').then(result => console.log(result) // 10) // supongamos que este fetch devuelve 10`
`}`

`async function fetch10Combined() {`
  `const result = await fetch('...').then(result => result * 2) // supongamos que este fetch devuelve 10`
  `console.log(result) // 20`
`}`

_https://scotch.io/tutorials/javascript-promises-for-dummies_

_https://bevacqua.github.io/promisees/#_

Antes de `Promise` y `async/await`, la asincronía en JavaScript se manejaba exclusivamente con callbacks (funciones pasadas por parámetros). Esto terminaba haciendo el código muy complejo, difícil de leer y difícil de debuggear (a tal punto de que nació el término _callback hell_). `Promise` y `async/await` son distintas maneras de resolver código asincrónico:

• `async/await` fue propuesto como una simplificación del manejo de funciones asincrónicas, con el objetivo de simular sincronía donde no la hay (es decir, puedo plantear una función asincronica que me deje *forzarle sincronía* a invocaciones de otras funciones que pueden ser asincrónicas -lo cuál se logra con `await invocación()|-). Esto quiere decir que async/await viene más del lado del manejo de funciones, no de Promises en sí.

• `Promise` es un objeto nativo de JavaScript (más bien el constructor de objetos derivados de `Promise`) que sirve para definir un proceso que va a ser asincrónico y va a terminar siendo resuelto o rechazado. Como dijo @goncy Promise cuenta con un montón de métodos propios de su clase como `.race`, `.all`, `.then`, etc. y se maneja de manera distinta a async/await, en lugar de manejarse con una función única, se maneja encadenando el método `.then`.

Sin embargo, el punto donde se entrelazan los conceptos es (por lo general) el siguiente:
1. Defino alguna función que devuelve una Promise (por ejemplo una función que busca datos del servidor usando `fetch`).
2. Hago otra función que sea asincrónica (`async function ...`).
3. Fuerzo sincronía cuando invoco esa función que devuelve la Promise (`const result = await fetch(...)`).

Eso me permite laburar con el código de forma más limpia y entendible que si se usan sólo callbacks o sólo promises (no es que esos métodos no sirvan ni sean válidos).

`Async await está totalmente acoplado a promises, ya que await solo se le puede hacer a una promise`
`Toda su implementación es sintactic sugar de promises`