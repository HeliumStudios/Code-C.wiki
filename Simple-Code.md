Include this before implementation

`#include <stdio.h>` <br>
`#include <stdlib.h>`

<code>
int main (){
	
	int time,reste ,seconde=0,minute=0,heure=0,jour=0;
	printf("Entrez un temps : \n");
	scanf("%d",&time);
	jour = time/86400;
	reste = time -jour *86400;
	heure = reste / 3600;
	reste = reste - heure*3600;
	minute = reste /60;
	seconde = time %60;
	
	printf("%d jours %d heures %d minutes %d secondes",jour,heure,minute,seconde);
}
</code>

`int generer_nbr_aleatoire(int mini,int maxi);`
`int tirage_loto(int nbValeur);`
`void afficher_tab(int* tabValeur);`

`int main (){`
	
	`int n;`
	`printf("Combien de valeur voulez-vous tirer ?");`
	`scanf("%d",&n);`
	
	`tirage_loto(n);`
	
	`return 1;`
`}`

`int tirage_loto(int nbValeur){`
	`int tabTirage[nbValeur];`
	`for(int i = 0 ; i < nbValeur ; i++){`
		`tabTirage[i] = generer_nbr_aleatoire(1,49);`
	`}`
	`for(int i = 0 ; i < nbValeur ; i++){`
		`printf("%d\n", tabTirage[i]);`
	`}`
`}`

`int generer_nbr_aleatoire(int mini, int maxi){`
	`return mini + (rand()% (maxi-mini+1));`
`}	`

