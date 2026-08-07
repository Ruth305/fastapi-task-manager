# Task Manager API 

Nom : Ruth-Tchama Augusme
Matricule : AUGR05513100
Cours : LOG3550

## Installation 
pip install -r requirements.txt

## Demarrage
python -m uvicorn app.main:app --reload

## Amelioration personnelle
J'ai ajouté une route GET /tasks/filter qui permet de récupérer seulement certaines tâches (par exemple les non terminées) ou de les trier par titre, au lieu de toujours recevoir la liste complète.

## Documentation
http://127.0.0.1:8000/docs
