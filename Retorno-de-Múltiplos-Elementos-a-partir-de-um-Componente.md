## Estratégias para o retorno de múltiplos elementos a partir de um componente: 

**Obs:** Múltiplos elementos significa elementos adjacentes, não aninhados

**1. Div**

Solução mais utilizada

```
   export default props => 
    <div>
        <h1>Parte 1</h1>
        <h2>Parte 2</h2>
    </div>
```


**2. React.Fragment**

Nenhuma div será criada para envolver os elementos

```
    export default props => 
    <React.Fragment>
        <h1>Parte 1</h1>
        <h2>Parte 2</h2>
    </React.Fragment>
``` 

**3. Array**

Nenhuma div será criada para envolver os elementos

```
    export default props => 
    [
        <h1>Parte 1</h1>,
        <h2>Parte 2</h2>
    ]
```