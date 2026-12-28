#include <stdio.h>

// Input buffer lo migilipoyina invalid characters ni clear cheyadaniki
void clearInputBuffer()
{
    int c;
    while ((c = getchar()) != '\n' && c != EOF);
}

int main()
{
    int choice;
    double distanceKm, timeHours, speedKmh;
    double fuelLiters, fuelPrice, mileage, tripCost;

    do
    {
        printf("\n===== KINEMATIC CALCULATOR =====\n");
        printf("1. Calculate Distance\n");
        printf("2. Calculate Speed\n");
        printf("3. Calculate Time\n");
        printf("4. Calculate Fuel Mileage and Trip Cost\n");
        printf("5. Exit\n");

        printf("Enter your choice: ");
        if (scanf("%d", &choice) != 1)
        {
            printf("Invalid input! Please enter a number between 1 and 5.\n");
            clearInputBuffer();
            choice = 0; // loop continue avvadaniki
            continue;
        }

        switch (choice)
        {
            case 1:
                printf("Enter speed (km/h): ");
                if (scanf("%lf", &speedKmh) != 1) {
                    printf("Invalid numeric input!\n");
                    clearInputBuffer();
                    break;
                }

                printf("Enter time (hours): ");
                if (scanf("%lf", &timeHours) != 1) {
                    printf("Invalid numeric input!\n");
                    clearInputBuffer();
                    break;
                }

                if (speedKmh < 0 || timeHours < 0)
                    printf("Invalid input! Speed and time cannot be negative.\n");
                else
                {
                    distanceKm = speedKmh * timeHours;
                    printf("Distance = %.2lf km\n", distanceKm);
                }
                break;

            case 2:
                printf("Enter distance (km): ");
                if (scanf("%lf", &distanceKm) != 1) {
                    printf("Invalid numeric input!\n");
                    clearInputBuffer();
                    break;
                }

                printf("Enter time (hours): ");
                if (scanf("%lf", &timeHours) != 1) {
                    printf("Invalid numeric input!\n");
                    clearInputBuffer();
                    break;
                }

                if (distanceKm < 0 || timeHours <= 0)
                    printf("Invalid input! Distance cannot be negative and time must be > 0.\n");
                else
                {
                    speedKmh = distanceKm / timeHours;
                    printf("Speed = %.2lf km/h\n", speedKmh
