# Cerber

[![Testowanie złożenia](https://github.com/koder95/cerber/actions/workflows/ci.yml/badge.svg)](https://github.com/koder95/cerber/actions/workflows/ci.yml)

Serwis uwierzytelniający (Java 25 + Spring Boot 4) wydający tokeny JWT w ramach OAuth2/OIDC
lub w trybie dostosowanym do klienta (profil tokenu per klient, wtykowe typy grantów).

## Moduły

| Moduł | Zawartość | GitHub Packages |
|---|---|---|
| `cerber-prime` | logika biznesowa, własne interfejsy repozytoriów (porty persystencji) | tak |
| `cerber-integration` | client-API dla systemów integrujących się z Cerberem | tak |
| `cerber-web` | aplikacja Spring Boot (adaptery persystencji, endpointy) | nie – obraz Docker i JAR w Releases |

Współrzędne Maven: `pl.koder95:cerber` (parent), `pl.koder95:cerber-prime`, `pl.koder95:cerber-integration`.

## Budowanie lokalne

Wymagany JDK 25. Maven nie jest potrzebny – używany jest Maven Wrapper.

```powershell
.\mvnw.cmd clean verify
```

```powershell
java -jar cerber-web\target\cerber-web-1.0-SNAPSHOT.jar
```

Aplikacja nasłuchuje na porcie `9000`.

