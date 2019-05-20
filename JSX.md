# JSX

* JSX faz com que não haja a necessidade de manipular a DOM manualmente.

* Possui uma sintaxe muito parecida com html 

* Para utilizá-lo, há a necessidade de importar o React:

```
   import React from 'react'
```

* Durante o build, JSX é convertido para JS.

Obs: no contexto de JSX, utiliza-se {} para referenciar um trecho JS  

```
   export default (props) =>
       <div>
           <h1> {props.valor} </h1>
       </div>
```

**Exemplo:** Manipulação da DOM de forma manual

```
   import ReactDOM from 'react-dom'

   const lista = document.createElement('ul')
 
   let item = document.createElement('li')
   let texto = document.createTextNode('Pedro')
   item.appendChild(texto)
   lista.appendChild(item)

   item = document.createElement('li')
   texto = document.createTextNode('Ana')
   item.appendChild(texto)
   lista.appendChild(item)

   item = document.createElement('li')
   texto = document.createTextNode('Maria')
   item.appendChild(texto)
   lista.appendChild(item)

   const elemento = document.getElementById('root')
   elemento.appendChild(lista)

```

**Exemplo:** usando JSX

```
   import ReactDOM from 'react-dom'
   import React from 'react'

   const element = document.getElementById('root')

   ReactDOM.render(
       <ul>
           <li>Pedro</li>
           <li>Ana</li>
           <li>Maria</li>
       </ul>
       , element)
```