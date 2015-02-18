* [Site](http://nsa-observer.laquadrature.net/) 
* [mailing-list](https://laquadrature.net/cgi-bin/mailman/listinfo/nsaobserver)
**IMPORTANT**: 
* if you note a problem, an item or a feature missing, you can tell us here: [nsa-observer/issues](https://github.com/nsa-observer/database/issues)
* we recommend to use the tools [nsa.imirhil.fr](https://nsa.imirhil.fr/pages) for a research within ALL the documents (see [nsa-doc-search](https://github.com/nsa-observer/nsa-doc-search) and [documents](https://github.com/nsa-observer/documents) for more informations)
# I want to add an item
1. If you want to add some items, you need to log in. You can do it a the bottom of the website, in the "For admins" section.
2. if you're on an existing item, you can click on the "new item" button, and complete the following template: 
```
===  ===
""Short Description"" : 
""Category"" :
""Alias"" :
""Family"" :
""Agency"" :
""Tags"" : 
""Compartments"" : 
""Related items"" :
""Related items (Parents)"" :
""Related items (Children)"" :
""Status"" :
""Links"" :
* [ | ]
```
## Explication 
**=== NAME ===** ex: === PRISM === always in CAPSLOCK
**""Alias"" :** ex:  [[US-3136]] add the suffixe when you find it, as follow : [[US-3136-OF]]
**""Short Description"" :**  ce qu'il fait, où, et comment, ce n'est pas la peine de recopier tout un article de presse ou de wikipedia, seulement le plus important.
**""Category"" :** program OR attack vector (see Family)
* A program is a technical solution of some sort (ex: a  database,  satellite collection, etc.) or a group of programs.
**""Family"" :**
* **Collect** : A collection program attempts to retrieve signal by any mean necessary (either global or local)
* **Process** : Such a program receives raw data (think packets), attempts to read     from  it  and stores this information in a database
* **Database** : Stores data for later use
* **Target** : Once  the processed signal is stored, targeting allows the analyst to find new targets
* **Attack** : Once a target is found, it is attacked in order to collect more informations
* **attack vector**     An attack vector is any kind of attack tool, software (ex: trojan) or hardware (ex: USB bug).
 * **software**           Any bytecode executed on an target computer (ex: Trojan, keylogger, etc.)
 * **hardware**        Any physical  deployed in target environment (ex: USB or video cable implant)
 * **network**           Any network operation executed on target network traffic (ex: packets manipulation, stream injection)
**""Related items"" :** list of related items, separated by whitespaces, between [[ ]] (see "example")
**""Related items (parents)"" :**  its parent if it's a sub-program --> *ONLY* if it is *directly*  under (n+1) above it                                               
**""Related items (children)"" :**  its child(ren)  --> *ONLY* if it is directly beneath (n-1) it                                                
**""Compartments"" :**  [[TOP SECRET]] [[SI]] [[REL TO USA]] [[FVEY]] 
You can [electrospaces.blogspot](http://electrospaces.blogspot.fr/2013/09/the-us-classification-system.html) for a list.
**""Agency"" :** NSA|GCHQ
**""Status"" :** either active|inactive|unknown  (unknown si vous ne savez pas.)
**""Links"":**
* [ | ]* 
* [http://wikipedia|Wikipedia]
* [http://src|Source PDF/document]
* [http://etc|More]
## TAGS
For a list of the tags, you can check at the bottom of the website: https://www.nsa-observer.net/
