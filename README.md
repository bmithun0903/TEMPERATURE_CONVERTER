# TEMPERATURE_CONVERTER

#include <stdio.h>

int main()
{
    float temp, result;
    int choice;

    printf("===== TEMPERATURE CONVERTER =====\n");
    printf("1. Celsius to Fahrenheit\n");
    printf("2. Fahrenheit to Celsius\n");

    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    if (choice == 1)
    {
        printf("Enter temperature in Celsius: ");
        scanf("%f", &temp);

        result = (temp * 9 / 5) + 32;

        printf("Temperature in Fahrenheit = %.2f F\n", result);
    }
    else if (choice == 2)
    {
        printf("Enter temperature in Fahrenheit: ");
        scanf("%f", &temp);

        result = (temp - 32) * 5 / 9;

        printf("Temperature in Celsius = %.2f C\n", result);
    }
    else
    {
        printf("Invalid choice!");
    }

    return 0;
}
