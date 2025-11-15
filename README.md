# Emplyoee-database
Create Employee Database using Structure and Display Information. Design a C program to display the information of all employees in a company sorted by their salaries, from highest to lowest. Each employee's information, including their employee ID and salary, is stored in a database using arrays and structures

  #include<stdio.h>
  
  #include<string.h>
  
  struct employee
  
  {
  
    int id[20];

    int salary[20];

    char name[10][20];
    
  };
  
 int main()
 
  {
    int i,j,n;
    
    printf("Enter the number of Employees\n");
    
    scanf("%d",&n);
    
    struct employee em;
    
    for(i=0;i<n;i++)
    {
        printf("\nFor Employee %d",i+1);
        printf("\nEnter the Employee Id\n");
        scanf("%d",&em.id[i]);
        printf("Enter the Employee Salary\n");
        scanf("%d",&em.salary[i]);
        printf("Enter the Employee Name\n");
        scanf("%s",&em.name[i]);
        
    }
        printf("_____________________________\n");
        printf("    EMPLOYEE INFORMATION TABLE\n");
        printf("_____________________________\n");
        printf("Id  \t  Name  \t  Salary\n");
        printf("_____________________________\n");
        
        for(i=0;i<n;i++)
        {
        printf("%d  \t  %s  \t  %d\n",em.id[i],em.name[i],em.salary[i]);
        printf("_____________________________\n");
        }
      
      for (i = 0; i < n - 1; i++)
    {
        for (j = 0; j < n - 1 - i; j++) 
        {
            if (em.salary[j] < em.salary[j + 1]) 
            {

                int temp_salary = em.salary[j];
                em.salary[j] = em.salary[j + 1];
                em.salary[j + 1] = temp_salary;

                int temp_id = em.id[j];
                em.id[j] = em.id[j + 1];
                em.id[j + 1] = temp_id;
  
                char temp_name[20];
                strcpy(temp_name, em.name[j]);
                strcpy(em.name[j], em.name[j + 1]);
                strcpy(em.name[j + 1], temp_name);
            }
        }
    }  
    printf("\n\n");
    printf("_____________________________\n");
    printf("EMPOLYEE INFORMATION TABLE IN DESCENDING SALARY ORDER\n");
    printf("_____________________________\n");
    printf(" Id \t Name \t Salary\n");
    printf("_____________________________\n");
    
    for (i = 0; i < n; i++)
    {
        printf("%d \t %s \t %d\n", em.id[i], em.name[i], em.salary[i]);
    printf("_____________________________\n");
    }

    return 0;
}
