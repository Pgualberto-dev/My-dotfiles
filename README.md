# My Dotfiles

Configurações do meu desktop Linux, rodando em **Niri** (compositor Wayland tiling) + **Noctalia** (shell/UI).

## Screenshots

![Desktop 1](assets/desktop-1.png)
![Desktop 2](assets/desktop-2.png)
![Desktop 3](assets/desktop-3.png)
![Desktop 4](assets/desktop-4.png)

## Stack

| Componente        | Ferramenta   |
|--------------------|--------------|
| Sistema Operacional | CachyOS (Arch-based) |
| Window Manager      | [Niri](https://github.com/YaLTeR/niri) |
| Shell/UI            | [Noctalia](https://github.com/noctalia-dev/noctalia-shell) |
| Terminal             | Kitty |
| Shell (CLI)          | Fish |
| Monitor de sistema   | btop |
| Info de sistema      | Fastfetch |

## Instalação

> ⚠️ Recomendo revisar cada arquivo antes de aplicar — atalhos de teclado e caminhos podem estar ajustados para o meu setup específico.

### 1. Pré-requisitos

Instale o compositor e o shell (em uma distro Arch-based, via `yay` ou `paru`):

```bash
yay -S niri noctalia-shell kitty fish btop fastfetch
```

### 2. Clone este repositório

```bash
git clone https://github.com/Pgualberto-dev/My-dotfiles.git
cd My-dotfiles
```

### 3. Faça backup das suas configs atuais

```bash
mkdir -p ~/.config-backup
for dir in niri noctalia kitty fish btop fastfetch; do
  [ -d ~/.config/$dir ] && mv ~/.config/$dir ~/.config-backup/
done
```

### 4. Copie as configs para o lugar certo

```bash
cp -r niri ~/.config/niri
cp -r noctalia ~/.config/noctalia
cp -r kitty ~/.config/kitty
cp -r fish ~/.config/fish
cp -r btop ~/.config/btop
cp -r fastfetch ~/.config/fastfetch
```

### 5. Defina o Fish como shell padrão (opcional)

```bash
chsh -s $(which fish)
```

### 6. Reinicie a sessão

Faça logout e entre novamente selecionando **Niri** na tela de login para aplicar tudo.

## Estrutura

```
dotfiles/
├── niri/         # configs do window manager (keybinds, layout, animações, etc.)
├── noctalia/     # configs do shell (barra, widgets, calendário)
├── kitty/        # config do terminal
├── fish/         # config do shell interativo
├── btop/         # config do monitor de sistema
└── fastfetch/    # config do fetch de sistema
```

## Licença

Sinta-se livre para usar, copiar e adaptar como quiser.
