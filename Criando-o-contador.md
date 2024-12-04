## Implementando **concluir tarefas**

### Incluir o estado de "**concluído**" a estrutura de dados

No componente `Main`, ajuste o estado para que cada tarefa seja representada como um objeto com dois campos, `texto` e `estaConcluido`.

**Em `main/index.js`:**

```javascript
const addTarefas = (tarefa) => {
  setListaTarefas([...listaTarefas, { texto: tarefa, estaConcluido: false }]);
};
```

### Criando a **função de alternância**

Crie uma função chamada `tarefaConcluida` que altera o valor de `estaConcluido` para o oposto (`true` ou `false`) quando uma tarefa específica for clicada.

**Ainda em `main/index.js`:**

```javascript
const tarefaConcluida = (index) => {
  const atualizaTarefa = [...listaTarefas];
  atualizaTarefa[index].estaConcluido = !atualizaTarefa[index].estaConcluido;
  setListaTarefas(atualizaTarefa);
};
```

---

### Passando a função para o componente de `Card` como *prop*

Envie a função `tarefaConcluida` como uma propriedade (*prop*) para o componente `Card`.

**Em `main/index.js`:**

```javascript
<Card listaTarefas={listaTarefas} tarefaConcluida={tarefaConcluida}/>
```

---

### Ajustando o componente `Card` para alternar o estado da tarefa

No componente `Card`, use a função `tarefaConcluida` para atualizar o estado das tarefas ao clicar usando o index do *array* como referencia. Use o `item.estaConcluido` para verificar se a tarefa está concluída e realizar as alterações de estilo quando cumprir a condição.

**Em `card/index.js`:**

```javascript
export default function Card({ listaTarefas, tarefaConcluida }) {
  return (
      <FlatList
        data={listaTarefas}
        ListEmptyComponent={<EmptyList />}
        renderItem={({ item, index }) => (
          <View style={styles.taskItem}>
            <TouchableOpacity onPress={() => tarefaConcluida(index)}>
              <Text
                style={{
                  fontSize: 16,
                  color: item.isComplete ? '#808080' : '#F2F2F2',
                  textDecorationLine: item.isComplete ? 'line-through' : 'none',
                }}
              >
                {item.estaConcluido ? '✔️ ' : '⚪'}   {item.text}
              </Text>
            </TouchableOpacity>
          </View>
        )}
      />
  );
}
```

---

## Implementando **o contador** de tarefas

### Contador: **tarefas criadas**

Para contar as tarefas criadas, passe o estado `listaTarefas` para o componente `Counter` como uma *prop*.

**Em `main/index.js`:**

```javascript
<Counter contTarefas={listaTarefas} />
```

**Exibindo o contador na interface**

No componente `Counter`, receba a *prop* `contTarefas` e use a função `length` para contar o número de itens no *array*.

**Em `counter/index.js`:**

```javascript
<Text style={styles.tasksContainerCount}>{contTarefas.length}</Text>
```

---
### Contador: **tarefas concluídas**

Vamos criar uma função para armazenar as tarefas concluídas. Use a função `filter` para filtrar as tarefas cujo campo `estaConcluido` seja `true`. A função `filter` cria um novo *array* contendo apenas os itens que atendem à condição passada para ela.

**Em `counter/index.js`:**

```javascript
export default function Counter({ contTarefas }) {
  const tarefasConcluidas = contTarefas.filter((tarefa) => tarefa.estaConcluido).length;
```

Por fim, adicione a função criada para apresentar a quantidade de tarefas que foram marcadas como concluídas.

```javascript
<Text style={styles.tasksContainerCount}>{contTarefas.length}</Text>
```

Nosso código final ficará desta forma:

```javascript
export default function Counter({ contTarefas }) {
  const tarefasConcluidas = contTarefas.filter((tarefa) => tarefa.isComplete).length;

  return (
    <View style={styles.tasksContainer}>
      <View style={styles.tasksContainerText}>
        <Text style={[color: "#4EA8DE", styles.taskText]}>Tarefas criadas</Text>
        <Text style={styles.tasksContainerCount}>
        {contTarefas.length}
        </Text>
      </View>
      <View style={styles.tasksContainerText}>
        <Text style={[ color: "#8284FA", styles.taskText]}>Concluído</Text>
        <Text style={styles.tasksContainerCount}>
          {tarefasConcluidas}
        </Text>
      </View>
    </View>
  );
}
```