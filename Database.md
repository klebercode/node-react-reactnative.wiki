Criando uma database com sequelize-cli:
```
yarn sequelize migration:create --name=create-users
```

Rodar as migrações:
```
yarn sequelize db:migrate 
```
> _Caso tenha instalado a base de dados em um docker com porta diferente, você tem que especificar a porta no database.js_


Desfaz última migration:
```
yarn sequelize db:migrate:undo
```

Desfaz todas as migrations:
```
yarn sequelize db:migrate:undo:all
```