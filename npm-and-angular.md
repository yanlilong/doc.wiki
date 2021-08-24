1.  Permission von node_modules
alle globale Package werden in `/usr/local/lib/node_modules/` installiert.
Wenn es permission fehler bei der Installation gibt, überprüfen Permission mit folgende command:
`ls -la /usr/local/lib/node_modules`
Der Ordner node_module gehört zu Root User
`drwxr-xr-x 3 root root`
ändern User:
`sudo chown -R ownerName: /usr/local/lib/node_modules`

