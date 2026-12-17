# Widget Bitcoin

Petit widget de bureau qui affiche le **cours du Bitcoin** : prix, variation sur 24 h et courbe des dernières 24 heures. Les données viennent de CoinGecko. Il existe en deux versions, **Windows** et **Linux**, avec le même aspect.

## Télécharger

| | 🪟 **Windows** | 🐧 **Linux** |
|---|---|---|
| Systèmes | Windows 10 et 11 | Debian, Ubuntu, Linux Mint, Fedora… (64 bits) |
| Téléchargement | [**Archive `.zip` du script**](https://github.com/choisnel56-ui/bitcoin-widget/archive/refs/heads/main.zip) | [**Paquet `.deb` ou archive `.tar.gz`**](https://github.com/choisnel56-ui/bitcoin-widget-Linux/releases/latest) |
| Code source | ce dépôt | [bitcoin-widget-Linux](https://github.com/choisnel56-ui/bitcoin-widget-Linux) |
| Installation et détails | [voir plus bas](#version-windows) | [README de la version Linux](https://github.com/choisnel56-ui/bitcoin-widget-Linux#installation) |

<table>
<tr>
<td align="center"><img src="docs/screenshots/bitcoin.png" alt="Widget Bitcoin sous Windows" height="230"><br><em>Windows</em></td>
<td align="center"><img src="https://raw.githubusercontent.com/choisnel56-ui/bitcoin-widget-Linux/main/docs/bitcoin-linux.png" alt="Widget Bitcoin sous Linux" height="230"><br><em>Linux</em></td>
</tr>
</table>

## Fonctions

| Fonction | Windows | Linux |
|---|:---:|:---:|
| Prix en euros ou en dollars, variation sur 24 h | ✅ | ✅ |
| Courbe des 24 dernières heures | ✅ | ✅ |
| Plus haut et plus bas des 24 h au survol | ✅ | ✅ |
| Premier plan, déplacement à la souris, position retenue | ✅ | ✅ |
| Largeur réglable en tirant le bord droit, largeur retenue | ✅ | ✅ |
| Opacité réglable | — | ✅ |
| Démarrage automatique depuis le clic droit | — (raccourci dans `shell:startup`) | ✅ |

## Version Windows

### Fonctions

- Prix en euros ou en dollars, avec la variation sur 24 h.
- Courbe des 24 dernières heures.
- Toujours au premier plan, si vous le voulez. On le déplace à la souris, et sa position est retenue.
- Clic droit : devise, premier plan, actualiser, réduire, quitter.
- Largeur réglable : tirez le bord droit du widget avec la souris (le texte garde sa taille). La largeur est retenue.

Les réglages sont enregistrés dans `%APPDATA%\BitcoinWidget\settings.json`.

### Prérequis

- Windows 10 ou 11, avec Windows PowerShell 5.1 (présent par défaut).
- Une connexion Internet, pour joindre l'API publique de CoinGecko (sans clé).

### Utilisation

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File BitcoinWidget.ps1
```

**Lancement automatique à l'ouverture de session :** créez un raccourci avec cette commande dans le dossier Démarrage. Pour l'ouvrir, faites `Win+R`, tapez `shell:startup`, puis validez.

`icon.ico` sert d'icône au raccourci.

### Technologies

- PowerShell 5.1 + WPF (XAML)
- [API CoinGecko](https://www.coingecko.com/api/documentation)

## Version Linux

Programme en C# / .NET 10 avec [Avalonia UI](https://avaloniaui.net/), livré en paquet `.deb` ou en archive `.tar.gz`, sans rien d'autre à installer. Installation, utilisation et compilation : voir le [README de bitcoin-widget-Linux](https://github.com/choisnel56-ui/bitcoin-widget-Linux#readme).

```bash
sudo apt install ./bitcoin-widget_1.0.0_amd64.deb
```

## Licence

Distribué sous licence [MIT](LICENSE) : vous pouvez utiliser, copier, modifier et redistribuer ce code librement, à condition de conserver la mention de copyright et le texte de la licence. Le logiciel est fourni « tel quel », sans garantie.
