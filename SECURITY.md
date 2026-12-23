# Sicurezza di FLX

## Segnalare una vulnerabilità

Se trovi un problema di sicurezza in FLX, **non aprire una issue pubblica**.

Usa la segnalazione privata di GitHub: scheda **Security** del repository interessato → **Report a vulnerability**. La segnalazione resta visibile solo ai manutentori.

Indica, se possibile:

- la parte di FLX coinvolta e la versione o il commit;
- i passi per riprodurre il problema;
- l'impatto che ti aspetti (quali dati o funzioni sono esposti).

Confermeremo la ricezione entro 3 giorni lavorativi (procedura in [`risposta-incidenti.md`](https://github.com/Flow-Logic-eXecution/flx-docs/blob/main/docs/risposta-incidenti.md)). Ti chiediamo di non rendere pubblico il problema finché non è stato corretto.

## Ambito

FLX è un progetto in sviluppo e non è ancora usato con dati reali. Le scelte di sicurezza sono documentate in [ADR](https://github.com/Flow-Logic-eXecution/flx-docs/tree/main/docs/adr) e nel [threat model](https://github.com/Flow-Logic-eXecution/flx-docs/blob/main/docs/threat-model.md).

Non sono ammessi test su installazioni di FLX che non siano le tue, né attacchi di tipo denial of service, ingegneria sociale o accesso a dati altrui.
