Un intent est une méthode de communication entre 2 composants dans le système Android, par exemple
entre 2 activities. Il comprend:
	
	-Composant
	-Action
	-Catégorie
	-Données
	-Type
	-Extra
	-Flag

	exemple:
		Intent i = new Intent();
		String[] noms = new String[] {"Dupont", "Dupond"};
		i.putExtra(FirstClass.NOMS, noms);