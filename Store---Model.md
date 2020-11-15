Modelo sujeito a alterações

```
{
  User*: {
    token: string,
    avatar: string,
  },

  Session*: {
    score: number
    config: object,
    questions: Array[Object],
    answers: Array [Object]
  }
}
```

* reducers