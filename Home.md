### ### ### ###### ### ### ### ### ### ###>   **CARRERA CICLISTA**### ### ### ### ### ### ### ### 
> AÑADIR COMENTARIO INTRODUCTORIO

> En el enlace puesto a continuación se encuentra del README, donde leereis el objetivo e integrantes.

> [README](https://github.com/aigora/twQ103-carrera-ciclista/blob/master/README.md)

> También hemos creado un logo para el programa, para hacerlo más llamativo.
> ![LOGO CICLISTAS](https://github.com/aigora/twQ103-carrera-ciclista/blob/master/logo.png)


> Ahora desmenuzaremos el código explicando las acciones del programa.
> * Funcion que permite acceder al programa a los usuarios adecuados:
> ```
> int existeUsuario(Tcontrasenna usuarioValido[], char username[], char password[])
> {
> 	int valido, i;
> 	for (i = 0; i < 3; i++)
> 		{
> 			valido = strcmp (usuarioValido[i].usuario, username) ||
> 									strcmp (usuarioValido[i].clave, password); 
> 			if (valido == 0) break;
> 		}
> 	return valido;
> }


> void buscar(Corredores *corredores)
> {
> 	int dorsal;
> 	int i;
> 	printf("Ingrese el numero de dorsal\n");
> 	scanf("%d", &dorsal);
> 	for(i=0;i<=100;i++)
> 	{
> 		if(corredores[i].dorsal== dorsal)
> 		{
> 			print(corredores);
> 			return;
> 		}
> 	}
> 	printf("El corredor no ha sido encontrado o ha sido eliminado previamente\n\n");
> }
> ```
> * Selecciona el tiempo en h, mins y s de cada corredor:
> ```
> void tiempos(Corredores *corredores)
> {
> 	int dorsal;
> 	int i;
> 	printf("Introduce el dorsal: ");
> 	scanf("%d", &dorsal);
> 	
> 	for(i=0;i<=100;i++)
> 	{
> 		if(corredores[i].dorsal == dorsal)
> 		{	
> 			printf("Ingrese los tiempos(horas, minutos, segundos) \n");
> 			printf("Introduce horas\n ");
> 			scanf("%d", &corredores[i].tiempo.horas);
> 			do
> 			{
> 				printf("Introduce mins\n ");
> 				scanf("%d", &corredores[i].tiempo.mins);
> 				if(corredores[i].tiempo.mins > 60)
> 				{
> 					printf("Los minutos deben ser menores de 60\n");
> 				}
> 			}while(corredores[i].tiempo.mins > 60);
> 			
> 			do
> 			{
> 				printf("Introduce segundos\n ");
> 				scanf("%d", &corredores[i].tiempo.segundos);
> 				if(corredores[i].tiempo.segundos > 60)
> 				{
> 					printf("Los segundos deben ser menores de 60\n");
> 				}
> 			} while(corredores[i].tiempo.segundos > 60);
> 		return;
> 		}
> 	}
> }
> ```
> * Elimina los datos de los corredores del registro:
> ```
> void eliminar(Corredores *corredores)
> {
> 	char dni[10];
> 	dni[0] = '\0';
> 	int i, u;
> 	printf("Ingrese el dni que desea Eliminar\nLos Datos no seran Recuperados:\n");
> 	scanf("%s", dni);
> 		
> 	for(i=0 ; i < 100 ; i++)
> 	{
> 		if (strcmp(corredores[i].dni, dni)==0)
> 		{
> 			printf("Se elimino el corredor\n");			
> 			print(corredores);
> 			
> 			corredores[i].nombre[0] = '\0';
> 			corredores[i].apellido[0] = '\0';
> 			corredores[i].dorsal= 0;
> 		}
> 	}
> }
> ```
> * Coge los datos de los corredores y los ordena de menor a mayor según su tiempo de carrera:
> ```
> void ordenar (Corredores *corredores, int last_dorsal)
> {
>   int i, j, aux;
>   int ob = 0;
>   
>   for (i = last_dorsal-2; i>= 0+1 ; i--)
>   {
>     for (j = 0; j<= i-1 ; j++)
>     {
> 		if (corredores[j].tiempo.horas > corredores[j+1].tiempo.horas)
> 		{
>            		 aux = corredores[j].tiempo.horas;
>           		  corredores[j].tiempo.horas = corredores[j+1].tiempo.horas;
>            		 corredores[j+1].tiempo.horas = aux;
> 		}
>     		else if (corredores[j].tiempo.horas == corredores[j+1].tiempo.horas)
> 		{
> 			if(corredores[j].tiempo.mins > corredores[j+1].tiempo.mins)
> 			{
>     		  	   aux = corredores[j].tiempo.mins;
>              		   corredores[j].tiempo.mins = corredores[j+1].tiempo.mins;
>             		   corredores[j+1].tiempo.mins = aux;;    
> 			}
> 			else if(corredores[j].tiempo.mins == corredores[j+1].tiempo.mins)
> 			{
> 				if(corredores[j].tiempo.segundos > corredores[j+1].tiempo.segundos)
> 				{
> 	    				aux = corredores[j].tiempo.segundos;
> 					corredores[j].tiempo.segundos = corredores[j+1].tiempo.segundos;
> 					corredores[j+1].tiempo.segundos = aux;;		  
> 				}
> 			}
> 		}
>       ob ++;
>     }
>   }
> }
> ```
> * Imprime en pantalla los datos de los corredores después de ordenarlos e identificar el ganador:
> ```
> void clasificaciones(Corredores *corredores, int last_dorsal)
> {

> 	int i, j,contador;
>     ordenar(corredores, last_dorsal);
>     
>     printf("Seleccione el pais anfitrion de la vuelta ciclista\t");
>     scanf("%s", corredores[last_dorsal-1].anfitrion);
>     printf("\n\tEn este gran premio de %s:", corredores[last_dorsal-1].anfitrion);
>     
>     for(i = 0 ; i < last_dorsal -2 ; i++ )
> 	{
> 		if (corredores[i].dorsal != 0)
> 		{
>     			printf("\n\t\t-%dº -> dorsal: %d ", i+1, corredores[i].dorsal);			
> 		}	
> 		else if (corredores[i].dorsal == 0)
> 		{
> 			printf("\n\t\t-%dº -> dorsal: %d (corredor eliminado)", i+1, corredores[i].dorsal);	
> 		}
>     }
>     
>     printf("\n\tEl dorsal del mejor tiempo es: %d", corredores[0].dorsal);
>     printf("\n\tEl dorsal del peor tiempo es: %d \n\n", corredores[last_dorsal-2].dorsal);
>     
>     return;
> }
> ```
> * Crea un archivo que recoge los datos de los corredores después de ordenarlos:
> ```
> void imprimir_tiempos(Corredores *corredores, int last_dorsal)
> {
> 	FILE *f;
> 	int i;
> 	Tcontrasenna autorizado [3], acceso;
> 	strcpy (autorizado[0].usuario, "admin1"); strcpy (autorizado[1].usuario, "admin2"); strcpy (autorizado[2].usuario, "admin3");
> 	
> 	f=fopen("tiempo.txt","w");
> 	
> 	if( f==NULL ) 
> 	{
> 		printf("Error al abrir el fichero\n");
> 	}
> 	else
> 	{
> 		for(i=0; i<last_dorsal -1; i++)
> 		{
> 			fprintf(f,"Dorsal: %d\t", corredores[i].dorsal);
> 			if (corredores[i].dorsal!=0)
> 			{
> 				fprintf(f,"\n%d h : ", corredores[i].tiempo.horas);
> 		    		fprintf(f,"%d min : ", corredores[i].tiempo.mins);
> 		    		fprintf(f,"%d s\n", corredores[i].tiempo.segundos);
> 			}
> 		  	  else if(corredores[i].dorsal==0)
> 		 	 {
> 				fprintf(f,"(Corredor eliminado)\n");		    	
> 			 }
> 		}
> 		for (i = 0; i < 1; i++)
> 		{
> 			fprintf(f,"\n\tEl usuario que ha modificado el programa ha sido: %s", autorizado[i].usuario);
> 		}
> 		
> 	}
> 	fclose(f);
> }
> ```
> * Finaliza el programa:
> ```
> void fin()
> {
> 	printf("El programa ha sido finalizado con exito");
> 	return;
> }
> ```
> Y así se ve la salida por consola final.
> ![SCREENSHOT APP](https://github.com/aigora/twQ103-carrera-ciclista/blob/master/PANTALLAZO%20APLICACION.png)
> El siguiente enlace os llevará al diagrama de flujo del trabajo, sirve de guía para seguir paso a paso la ejecución de la aplicación.
> [DIAGRAMA DE FLUJO](https://github.com/aigora/twQ103-carrera-ciclista/blob/master/DIAGRAMA%20DE%20FLUJO%20INFOR.pdf)
