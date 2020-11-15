Modelo sujeito a alterações

```
{
  User*: {
    token: string,
    avatar: string,
  },

  Session*: {
    placar: number
    config: object,
    questions: Array[Object],
    answers: Array [Object]
  }
}
```

* reducers