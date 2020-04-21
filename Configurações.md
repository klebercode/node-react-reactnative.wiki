# No VSCode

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