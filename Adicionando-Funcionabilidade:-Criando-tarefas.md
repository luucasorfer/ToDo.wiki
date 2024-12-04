## **Adicionando Estado ao Formulário**

O primeiro passo para permitir que o formulário adicione uma nova tarefa é alterar o **estado** inicial do componente. O estado vai nos ajudar a armazenar a tarefa que o usuário digitar no campo de entrada.

 No arquivo `form/index.js`, importamos o `useState` uma funcionalidade vinda do *React*. Esse `useState` vai nos ajudar a guardar o valor que o usuário digitar no campo de texto.

No seu código o formulário um campo para a entrada de texto (`TextInput`) onde o usuário digita a tarefa. Agora, precisamos guardar esse valor em uma variável de estado.

No início do seu componente `Form`, adicione a linha de importação o `useState`:
  
```javascript
import { useState } from 'react';
```

O `useState` é um componente de *array*  que possui 2 posições, a primeira é uma variável e a segunda uma função, ele será usado para armazenar a tarefa que o usuário digitar.

O `useState` deve ser inserido no código após a abertura do meu componente principal da página, que pode ser identificado pelo seu inicio: `export Default`.

```javascript
const [tarefa, setTarefa] = useState('');
```

Assim criamos uma variável `tarefa` e uma função `setTarefa` que podemos usar para atualizar o valor da tarefa no futuro.

O valor digitado no campo de entrada será armazenado pelo `useState`. No componente `TextInput`, você deve adicionar as propriedades:

```javascript
value={tarefa} //valor que esta dentro do campo de texto
onChangeText={setTarefa}
```

Isso faz com que o valor do campo de entrada seja o valor da variável `tarefa`. Quando o usuário digitar algo, o React irá atualizar essa variável com o que foi digitado após a ação da função.

> *Explicação: useState*
> 
> O `useState('')` cria uma variável chamada `tarefa` com um valor inicial de uma string vazia. A função `setTarefa` é usada para atualizar o valor de `tarefa` conforme o usuário digita.

---
## **Buncando as Informações**

Até o momento, toda a informação está sendo armazenada mas não esta sendo enviada para nenhum lugar. Precisamos criar uma função para passar a informação armazenada para o componente pai (`Main`).

Vamos começar acessando o nosso `Main`, importando o `useState` e adicionado ele ao nosso função principal (`Main`).

 Adicione a linha de importação o `useState` no inicio do seu código:
 
```javascript
import { useState } from 'react';
```

Crie o `useState` iniciando com um *array* vazio, já que nossas tarefas serão armazenadas em uma lista:

```javascript
const [listaTarefas, setListaTarefas] = useState([]);
```

Logo abaixo da criação do `useState`, vamos adicionar uma função (`addTarefas`) que irá atualizar a lista de tarefas:

```javascript
const addTarefas = (tarefa) => {
  setListaTarefas([...listaTarefas, tarefa]);
};
```

Agora vamos buscar as informações que foram armazenadas passando a função criada via *`props`* para o nosso `Form`:

```javascript
<Form enviaTarefa={addTarefas} />
```

> *Explicação: Props*
> 
> ***props*** (abreviação de "propriedades") é um mecanismo usado para passar informações de um componente para outro. 

Dentro do componente `Form`, vamos receber a *props* `enviaTarefa`:

```javascript
export default function Form({ enviaTarefa }) {
```

E logo abaixo do `useState`, vamos criar uma função para capturar da informação armazenada e fazer a limpeza do campo de texto:

```javascript
function enviaTexto (){
  enviaTarefa(tarefa); // Envia as informações armazenadas
  setTarefa(''); // Limpa o campo de texto
}
```

Para finalizarmos no componente `Form`, vamos adicionar ao nosso botão (`TouchableOpacity`) a propriedade `onPress` que vai ativar a função `enviaTexto`  sempre que o botão for pressionado:

```javascript
onPress={enviaTexto}
```

> *Explicação*
> 
> Estamos passando a função `addTarefas` para o componente `Form` como uma propriedade (`enviaTarefa`), para que o formulário possa chamar essa função e adicionar a nova tarefa à lista.

---
## **Exibindo as Tarefas**

Agora, precisamos exibir as tarefas que o usuário adiciona. Além disso, vamos mostrar uma mensagem de "Nenhuma tarefa adicionada" caso a lista de tarefas esteja vazia.

No componente `Main`, vamos passar a lista de tarefas (`listaTarefas`) para o componente `Card`. 

```javascript
<Card listaTarefas={listaTarefas} />
```

No componente `Card`, vamos importar o `FlatList` junto aos demais componentes do *React-Native*. Ele será usado para renderizar as tarefas adicionadas, e caso não tenha nenhuma tarefa, exibir a mensagem "Nenhuma tarefa adicionada". 

```javascript
<FlatList
     data={listaTarefas} 
     ListEmptyComponent={<ListaVazia />}
     renderItem={({ item }) => (
       <View style={styles.taskItem}>
         <Text style={{ color: '#F2F2F2' }}>{item}</Text>
       </View>
     )}
   />
```

Desta forma finalizamos a parte de criação de tarefas.

> *Explicação: FlatList e suas propriedades*
> 
> O `FlatList` é um componente altamente otimizado do React Native, projetado para renderizar (exibir) listas longas de dados de maneira eficiente.
> 
> `data`: É a base de dados para o `FlatList`. Normalmente, é um *array* de objetos.
> 
> `renderItem`: É uma função usada para renderizar cada item da lista. Recebe um objeto com as propriedades `item` (dado do item atual) e `index` (índice do item na lista).
> 
> `ListEmptyComponent`: Componente exibido quando a lista está vazia (ou seja, o *array* não possui dados).
