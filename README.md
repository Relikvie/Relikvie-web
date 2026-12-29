# Relikvie – web

Statický web kapely Relikvie.

## Administrace

Po nasazení webu na Netlify bude administrace dostupná na `/admin/`.
Obsah spravuje Decap CMS a ukládá jej do `content/site.json` v repozitáři.

Upravitelné položky:
- slogan a hlavní text úvodní stránky,
- úvodní odstavec sekce O kapele,
- oznámení e-shopu,
- seznam koncertů (přidávání, úpravy a mazání),
- telefon a e-mail.

## Nasazení

1. V Netlify zvolit **Add new project → Import an existing project → GitHub**.
2. Vybrat repozitář `Relikvie/Relikvie-web`.
3. Build command nechat prázdný, publish directory nastavit na `.`.
4. Po nasazení nastavit pro Decap CMS GitHub OAuth provider podle dokumentace Netlify a Decap CMS.
5. V OAuth aplikaci nastavit callback URL `https://api.netlify.com/auth/done`. Client secret nikam veřejně neukládat ani neposílat do chatu.

Poznámka: Decap CMS GitHub backend vyžaduje, aby přihlášený editor měl právo zapisovat do tohoto repozitáře.

## Videa na pozadí

HTML odkazuje na tři MP4 soubory relativními názvy. Tyto soubory je nutné nahrát do kořene repozitáře nebo je později přesměrovat na samostatné video úložiště. Samotné HTML tedy ještě nezajišťuje přehrání videí na hostovaném webu.
