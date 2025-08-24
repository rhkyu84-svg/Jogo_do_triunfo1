# Jogo_do_triunfo1



#include<stdio.h>

int main () {
    int escolha;
    printf("Escolha carta 1 ou 2 :");
    scanf("%i",&escolha);

    if(escolha == 1) {
      // Carta 1
        // nome do país
        char pais[20]="Brasil";

        // População
        int pol= 7600;

        // Pib
        float PIB = 6.78;
        
        printf("Carta 1 perdeu ");
    }
    else if(escolha == 2) {
       // Carta 2
       
        // nome do país
        char pais1[20]="Brasil";

        // População
        int pol1= 7890;

        // Pib
        float PIB1 = 7.88;

       printf("Carte 2 venceu ");
    } else {
        printf("erro ");
    }
    return 0;
}