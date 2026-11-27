# ice_jobgarage
**FiveM jobgarage — ESX · QBox · QBCore · Standalone**

## 📌 Beskrivelse
`ice_jobgarage` er en jobbaseret garage til FiveM. Spillere med det rigtige job åbner garagen, vælger et køretøj i en overskuelig UI og får det spawnet med unik nummerplade, nøgler og valgfri GPS-blip.

Scriptets kerne er **krypteret**, mens **alle config-, sprog- og bridge-filer er åbne og kan redigeres**.
Krypteringen bruges kun som beskyttelse efter tidligere misbrug og ulovlig videredistribution.

---

## 🆓 Gratis på Tebex
👉 Download her: https://webshop.nrstudio.dk/

---

## 🎨 Tre layouts
Vælg layout pr. garage med `Layout = 'list' | 'grid' | 'compact'`, eller sæt en standard med `Config.UI.Layout`.

| List | Grid | Compact |
|:---:|:---:|:---:|
| <img src="docs/layout-list.webp" width="260"> | <img src="docs/layout-grid.webp" width="360"> | <img src="docs/layout-compact.webp" width="240"> |
| Rækker med lille billede | Store kort med fart, acceleration og håndtering | Tætte rækker uden billeder |

```lua
police = {
    Label  = 'Politi Garage',
    Layout = 'grid',
    ...
}
```

Læg et billede pr. køretøj i `html/img/<model>.webp` (eller `.png`) og dit eget logo som `html/img/logo.webp`.

---

## 📞 Support
Discord: **iceage7878y**

---

## 📜 Credits
- **visualz_blips** af [VisualzDevelopment](https://github.com/VisualzDevelopment/visualz_blips) (valgfri integration)
- Script & UI af **IceAge**
