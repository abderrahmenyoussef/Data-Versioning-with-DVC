## Compte rendu TP3 : Data Versioning avec DVC

### 1. Installation de DVC
Premièrement, DVC a été installé sur la machine pour permettre la gestion de versions des données.

### 2. Approche 1 : Utilisation de MinIO comme remote S3 local
1. **Déploiement de MinIO** :
	- Construction de l'image MinIO via `docker-compose`.
	- Configuration des credentials via un fichier `.env`.
	- Création d'un bucket nommé `mlops-dvc`.
	- ![Capture 1](captures/1.png)
2. **Initialisation de DVC** :
	- `dvc init` pour initialiser le projet DVC.
	- Suivi du dataset : `dvc add data/raw/iris.csv`.
	- Commit du fichier `data/raw/iris.csv.dvc` et modification de `.gitignore`.
3. **Déclaration du remote MinIO** :
	- `dvc remote add -d storage s3://mlops-dvc`
	- Configuration du remote :
	  - `dvc remote modify storage endpointurl http://localhost:9000`
	  - `dvc remote modify storage use_ssl false`
	  - `dvc remote modify storage region us-east-1`
	- Export des variables d'environnement :
	  - `export AWS_ACCESS_KEY_ID=$MINIO_ROOT_USER`
	  - `export AWS_SECRET_ACCESS_KEY=$MINIO_ROOT_PASSWORD`
4. **Synchronisation des données** :
	- `dvc push` pour envoyer les blobs vers MinIO.
	- ![Capture 2](captures/2.png)
	- `dvc pull` pour récupérer les données.
5. **Vérification des états** :
	- `dvc status` et `dvc status --cloud` pour vérifier la synchronisation.
	- ![Capture 3](captures/3.png)

### 3. Approche 2 : Utilisation d'un bucket AWS S3
1. **Création d'un bucket AWS S3** :
	- Bucket nommé `mlops-dvc-abdou`.
	- ![Capture 4](captures/4.png)
2. **Ajout du remote DVC (AWS S3)** :
	- `dvc remote add -d storage2 s3://mlops-dvc-abdou`
	- Définition de la région : `dvc remote modify storage2 region us-east-1`
		 - Export des variables d'environnement AWS :
			 - `export AWS_ACCESS_KEY_ID=$AWS_ACCESS_KEY_ID`
			 - `export AWS_SECRET_ACCESS_KEY=$AWS_SECRET_ACCESS_KEY`
			 - `export AWS_SESSION_TOKEN=$AWS_SESSION_TOKEN`
			 - `export AWS_DEFAULT_REGION=$AWS_DEFAULT_REGION`
3. **Test de connexion et synchronisation** :
	- `dvc push -r storage2` pour envoyer les données sur AWS S3.
	- ![Capture 5](captures/5.png)
	- Vérification du bucket AWS S3.
	- ![Capture 6](captures/6.png)
4. **Test de récupération (pull)** :
	- Suppression du fichier local : `rm data/raw/iris.csv`
	- Récupération via DVC : `dvc pull -r storage2`
	- Vérification que le fichier est bien restauré.
	- ![Capture 7](captures/7.png)

---
Ce TP a permis de mettre en place deux solutions de stockage distant pour le versioning des données avec DVC : une solution locale (MinIO) et une solution cloud (AWS S3), tout en assurant la reproductibilité et la traçabilité des datasets.
