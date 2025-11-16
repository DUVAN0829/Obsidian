
### 1. Instalar node
```
nvm install 24
```

### 2. plugins/coc.lua
```lua
return {
  {
    "neoclide/coc.nvim",
    branch = "release",
    build = "npm install",
  },
}
```

### 3. Angular global
```bash
npm install -g @angular/language-server typescript
```

### 4. Configurar COC angular

```
angular-language-server - Mason
vtsls - Mason
```

### 5. DevDepencie angular-language-server
```bash
npm install --save-dev @angular/language-server
```

### Borrar angular global
```bash
npm uninstall -g @angular/language-server typescript
```

