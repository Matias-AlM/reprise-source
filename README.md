# Reprise — fuente de SideStore

Fuente de [SideStore](https://sidestore.io) / AltStore para **Reprise**, el cliente iOS de Navidrome Connect.
Las IPA son **sin firmar**: SideStore las firma en tu iPhone con tu Apple ID.

## Añadir la fuente

[**Añadir a SideStore**](https://altdirect.app/?url=https://matias-alm.github.io/reprise-source/apps.json&app=com.matiasalm.reprise)

O a mano: SideStore → **Fuentes** → **+** → `https://matias-alm.github.io/reprise-source/apps.json`.

## Cómo se actualiza

Este repo lo mantiene el CI del repo privado de la app: cada tag `v*` sube la IPA a un Release de aquí y
antepone la versión a `apps.json`. No edites `apps.json` a mano.

## Licencia y código fuente

Reprise se basa en [Minidisc](https://github.com/Loriage/Minidisc), que a su vez se basa en
[Cassette](https://github.com/CassetteLab/cassette), bajo la **Mozilla Public License 2.0**
(texto en [LICENSE-MPL-2.0](LICENSE-MPL-2.0)). Cada Release incluye, junto a la IPA, el **código fuente
modificado cubierto por la MPL** (`reprise-<versión>-fuente-mpl.zip`, con su LICENSE, COPYRIGHT y NOTICE).
