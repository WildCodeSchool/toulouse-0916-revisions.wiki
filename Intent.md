On se sert d’un intent lorsqu’on veut communiquer entre activité, il doit contenir quelques informations essentielles:
	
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