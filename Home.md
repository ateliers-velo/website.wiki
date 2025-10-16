# comment créer un post/page sur le site web

- Préparations nécessaires :
	- Connectez-vous à votre compte Github (https://github.com/login)
	- Assurez-vous d'être membre de l'organisme [ateliers-velo](https://github.com/ateliers-velo). Si vous n'êtes pas encore membre, demandez dans #site-web en communiquant votre nom d'utilisateur github.
- Vous pourriez soit créer une affichage style blogue/annonce (qui paraîtra sur la [page des événements/annonces](https://bum.bike/fr/pages/evenements-and-actualites/)), ou une page web traditionnelle (qui paraîtra sur la [page d'acceuil](https://bum.bike/fr/pages/evenements-and-actualites/), dépendant des [tags que tu décides d'utiliser](https://github.com/ateliers-velo/website?tab=readme-ov-file#required-information-for-a-page-to-function)):
	- Pour ajouter **un post / affichage** au site web, visitez https://github.com/ateliers-velo/website/tree/main/src/content/posts.
	- Pour ajouter **une page** au site web, visitez https://github.com/ateliers-velo/website/tree/main/src/content/pages.
- dans les deux cas, le processus de base est le même :
	- en haut à droit: *Add file* > *Create new file*
	- Nommez votre fichier, en tenant compte que le nom du fichier sera le titre de votre affichage: *Annonce xyz.md* (l'extension doit toujours être .md. Assurez-vous de toujours ajouter l'extension .md à votre nom de fichier!)
	- Ajoutez vos contenus au fichier. Vous pouvez manipuler l'apparence de vos contenus textuels en utilisant un syntaxe [markdown](https://www.markdownguide.org/cheat-sheet/)
	- Cliquez sur *Commit changes...* (en haut à droit). 
		- 📸 Pour ajouter une image, vous pouvez soit utiliser du [syntaxe markdown](https://www.markdownguide.org/basic-syntax/#images-1) ou html (voir [cette exemple html](https://github.com/ateliers-velo/website/blob/23054303c4af602692e62d0f8f79c6a9f8a73f44/src/content/posts/5%407%20inter-atelier.md?plain=1#L5)). Dans les deux cas, l'image que vous voulez afficher doit être entreposé quelque part. Vous pourriez utiliser un URL pour une image située déjà quelque part en ligne ou, si votre image n'est pas déjà en ligne, vous allez devoir le téléverser vous-même :
			- Pour téléverser une image directement dans le dossier du site web, allez [ici](https://github.com/ateliers-velo/website/tree/main/src/imgs)
			- Cliquer *Add file* > *Upload file*.
			- Cliquer sur *Choose your files* et sélectionner votre fichier image
			- *Commit changes*