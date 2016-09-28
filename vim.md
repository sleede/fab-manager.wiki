télécharger le fichier sur http://www.drchip.org/astronaut/vim/vbafiles/AnsiEsc.vba.gz  
exécuter les commandes suivantes :
```
cd ~
wget http://www.drchip.org/astronaut/vim/vbafiles/AnsiEsc.vba.gz  
vim AnsiEsc.vba.gz
:so %
:q 
``` 
A la fin, vous devez avoir une arborescence du style :  
```
.vim
├── AnsiEsc.vba
├── autoload
│   └── AnsiEsc.vim
├── doc
│   ├── AnsiEsc.txt
│   └── tags
└── plugin
    ├── AnsiEscPlugin.vim
    └── cecutil.vim
```

Editez normalement votre fichier de log avec `vim app-stdout.log`  
Dans _vim_ pour activez/désactivez la conversion, utiliser la commande `:AnsiEsc`  

manuel complet de ce plug-in **vim** sur : http://www.drchip.org/astronaut/vim/doc/AnsiEsc.txt.html  
**Note:** nécessite vim version 7.2. La version 7.3 est conseillée