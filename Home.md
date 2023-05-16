![](https://img.shields.io/badge/Code%20Coverage-22.5%25-success?style=flat)

O UnityFoundation.UI foi desenvolvido com objetivo de consolidar funcionalidades referentes a interface visual com o usuário. 

Principais funcionalidades:

- Vários componentes pronto para utilização
- Sistema de controle de Views (Telas, Subtelas, componentes internos)

## Importação e uso da biblioteca

### Importação pelo GitHub

A forma mais simples de importar o pacote e garantir sempre ter uma versão atualizada é por meio da importação pela url do github.

Para isso abra o *Package Manager* e na opção de *Add package from git URL* adicione a seguinte url:

```
https://github.com/BrunoBiluca/unity-foundation-ui.git?path=/Assets/UnityFoundation.UI
```

Por meio desse link o Package Manager da Unity irá baixar o a pasta selecionada na raiz do projeto.

### Importação por .unitypackage

O pacote `unityfoundation-ui.unitypackage` pode ser baixado e importado no Editor da Unity.

Depois de importado alguns pacotes devem ser adicionados ao `manisfest.json` por serem dependências desses pacote.

```json
{
    "com.unity.inputsystem": "1.4.4",
    "com.unity.textmeshpro": "3.0.6"
}
```
