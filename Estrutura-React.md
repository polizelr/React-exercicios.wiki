
* **scr:** contém todos os componentes, código JS, entre outros
* **public:** contém a única página da aplicação (_index.html_). A partir dela, toda aplicação será carregada.
   * **_index.html_**: possui uma única div, cujo id=root. É dentro dessa div que o ReactDOM interagirá com a página para inserir conteúdo 

```
   import ReactDOM from 'react-dom'
   import React from 'react'

   const elemento = document.getElementById('root')
   
   ReactDOM.render(<h1>Olá React</h1>, elemento)

```




