# Comunicação Direta

Na comunicação direta, o componente pai tem uma referência para os componentes filhos e passa os dados via propriedade

**Exemplo:** 

_Membro.jsx_

```
   import React from 'react'

   export default props => 
       <div>
           {props.nome}
           <strong> {props.sobrenome} </strong>
       </div>
```

_FamiliaSilva.jsx_

```
   import React from 'react'
   import Membro from './Membro'

   export default props =>
       <div>       
           <Membro nome="Rafael" sobrenome="Silva"></Membro>
           <Membro nome="Ana " sobrenome="Silva"></Membro>       
       </div>
```

_index.js_

```
   import ReactDOM from 'react-dom'
   import React from 'react'
   import FamiliaSilva from './componentes/FamiliaSilva'

   const elemento = document.getElementById('root')

   ReactDOM.render(
       <div>
           <FamiliaSilva></FamiliaSilva>
       </div>
   , elemento)
```

**Comunicação direta**

_FamiliaSilva.jsx_

```
   import React from 'react'
   import Membro from './Membro'

   export default props =>
       <div>       
           <Membro nome="Rafael" sobrenome={props.sobrenome}></Membro>
           <Membro nome="Ana " sobrenome={props.sobrenome}></Membro>       
       </div>
```


_index.js_

```
   import ReactDOM from 'react-dom'
   import React from 'react'
   import FamiliaSilva from './componentes/FamiliaSilva'

   const elemento = document.getElementById('root')

   ReactDOM.render(
       <div>
           <FamiliaSilva sobrenome="Silva"></FamiliaSilva>
       </div>
   , elemento)
```


