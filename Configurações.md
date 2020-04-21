# No VSCode

Instalar:
```
yarn add prettier eslint-config-prettier eslint-plugin-prettier -D
```

Alterar: 
```
"eslint.autoFixOnSave": true,
```

Para: 
```
"eslint.autoFixOnSave": true,
"editor.codeActionsOnSave": {
  "source.fixAll.eslint": true
},
```