### 1. Instalar Maven
```
sdk install maven
```

### 2. Instalar SpringBoot
```
sdk install springboot
```

### 3. jdtls con Mason
```
jdtls
```

### 4. Integración de Lombok / plugin
```lua
return {
  {
    "mfussenegger/nvim-jdtls",
    ft = { "java" },
    config = function()
      local home = os.getenv("HOME")
      local lombok_path = home .. "/.local/share/lombok/lombok.jar"
      local mason_path = home .. "/.local/share/nvim/mason/packages/jdtls"
      local launcher_path = vim.fn.glob(mason_path .. "/plugins/org.eclipse.equinox.launcher_*.jar")
      local config_path = mason_path .. "/config_mac" -- usa config_linux o config_win según tu SO
      local workspace = home .. "/.cache/jdtls/workspace"

      -- Comando de arranque con soporte Lombok
      local cmd = {
        "java",
        "-javaagent:" .. lombok_path,
        "-Xms1g",
        "-Declipse.application=org.eclipse.jdt.ls.core.id1",
        "-Dosgi.bundles.defaultStartLevel=4",
        "-Declipse.product=org.eclipse.jdt.ls.core.product",
        "-Dlog.protocol=true",
        "-Dlog.level=ALL",
        "--add-modules=ALL-SYSTEM",
        "--add-opens",
        "java.base/java.util=ALL-UNNAMED",
        "--add-opens",
        "java.base/java.lang=ALL-UNNAMED",
        "-jar",
        launcher_path,
        "-configuration",
        config_path,
        "-data",
        workspace,
      }

      local root_dir = require("jdtls.setup").find_root({ "gradlew", "mvnw", ".git", "pom.xml", "build.gradle" })
      if not root_dir or root_dir == "" then
        return
      end

      require("jdtls").start_or_attach({
        cmd = cmd,
        root_dir = root_dir,
      })
    end,
  },
}
}
```

### Borrar todo de neovim
```shell
rm -rf ~/.config/nvim
rm -rf ~/.local/share/nvim
rm -rf ~/.local/state/nvim
```

