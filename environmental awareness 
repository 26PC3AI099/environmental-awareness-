#include <stdio.h>

void showTips() {
    printf("\n--- Save Environment Tips ---\n");
    printf("1. Plant at least 1 tree every year\n");
    printf("2. Use cloth bags, say no to plastic\n");
    printf("3. Switch off lights and fans when not in use\n");
    printf("4. Use public transport or cycle\n");
    printf("5. Save water - close tap while brushing\n");
    printf("6. Recycle paper, plastic and e-waste\n");
}

void carbonFootprint() {
    float km, electricity, footprint;
    printf("\nEnter km travelled by bike/car per day: ");
    scanf("%f", &km);
    printf("Enter electricity units used per day: ");
    scanf("%f", &electricity);

    footprint = (km * 0.12) + (electricity * 0.82);
    printf("\nYour approx CO2 emission = %.2f kg per day\n", footprint);

    if (footprint < 5)
        printf("Great! You are Eco-Friendly.\n");
    else if (footprint < 10)
        printf("Good, but try to reduce travel and power use.\n");
    else
        printf("Warning! High pollution. Plant trees and use public transport.\n");
}

int main() {
    int choice;
    printf("=== ENVIRONMENTAL AWARENESS PROGRAM ===\n");

    do {
        printf("\n1. Eco Tips\n");
        printf("2. Check My Carbon Footprint\n");
        printf("3. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        if (choice == 1)
            showTips();
        else if (choice == 2)
            carbonFootprint();
        else if (choice == 3)
            printf("\nGo Green! Save Earth for future.\n");
        else
            printf("Invalid choice. Try again.\n");

    } while (choice != 3);

    return 0;
}