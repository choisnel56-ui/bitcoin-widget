# Widget Bitcoin

Petit widget de bureau pour Windows qui affiche le **cours du Bitcoin** : prix, variation sur 24 h et courbe des dernières 24 heures. Les données viennent de CoinGecko.

![Widget Bitcoin](docs/screenshots/bitcoin.png)

## Fonctions

- Prix en euros ou en dollars, avec la variation sur 24 h.
- Courbe des 24 dernières heures.
- Toujours au premier plan, si vous le voulez. On le déplace à la souris, et sa position est retenue.
- Clic droit : devise, premier plan, actualiser, réduire, quitter.

Les réglages sont enregistrés dans `%APPDATA%\BitcoinWidget\settings.json`.

## Prérequis

- Windows 10 ou 11, avec Windows PowerShell 5.1 (présent par défaut).
- Une connexion Internet, pour joindre l'API publique de CoinGecko (sans clé).

## Utilisation

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File BitcoinWidget.ps1
```

**Lancement automatique à l'ouverture de session :** créez un raccourci avec cette commande dans le dossier Démarrage. Pour l'ouvrir, faites `Win+R`, tapez `shell:startup`, puis validez.

`icon.ico` sert d'icône au raccourci.

## Technologies

- PowerShell 5.1 + WPF (XAML)
- [API CoinGecko](https://www.coingecko.com/api/documentation)

## Licence

Distribué sous licence [MIT](LICENSE) : vous pouvez utiliser, copier, modifier et redistribuer ce code librement, à condition de conserver la mention de copyright et le texte de la licence. Le logiciel est fourni « tel quel », sans garantie.
