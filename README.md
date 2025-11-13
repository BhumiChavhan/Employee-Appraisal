// Online C compiler to run C program online
  #include <stdio.h>
    #include <string.h>

    struct Employee  {
        char name[100];
        int id;
        float salary;
        int service_year;
        float appraisal;
    };

    int main() {
        struct Employee emp[5];
        int n;
        printf("Enter number of Employees:");
        scanf("%d", &n);
        printf("\n");
        for (int i = 0; i < n; i++) {
            
            printf("Enter the Employee Name: ");
            scanf("%s", &emp[i].name);
            printf("Enter the Employee ID: ");
            scanf("%d", &emp[i].id);
            printf("Enter the Employee Salary: ");
            scanf("%f", &emp[i].salary);
            printf("Enter the Employee service Year: ");
            scanf("%d", &emp[i].service_year);
            printf("Enter the Employee Appraisal: ");
            scanf("%f", &emp[i].appraisal);
            printf("\n");
        }

        for(int i=0; i<n; i++){
            for(int j=1+i; j<n+1; j++){
                if(emp[i].salary<emp[j].salary){
                 char s1[25];
                 strcpy(s1,emp[i].name);
                 strcpy( emp[i].name,emp[j].name);
                 strcpy( emp[j].name, s1);

                 int temp=emp[i].salary;
                 emp[i].salary=emp[j].salary;
                 emp[j].salary=temp;
                
               emp.[i].id,emp[j].id
              Int s2=emp[i].id;
              emp[i].id=emp[j].id;
              emp[j].id=s2;
              }   
           } 
        }

        // Display details of all employees
        printf("\n====== Employee Details =====\n"); 
        printf("\n");
        for (int i = 0; i < n; i++) {
            printf("Employee Name: %s\n",emp[i].name);
             printf("---------------------------------------\n");
            printf("Employee ID: %d\n", emp[i].id);
            printf("---------------------------------------\n");
            printf("Employee Salary: %.f\n",emp[i].salary);
            printf("---------------------------------------\n");
            printf("Employee service Year: %d\n",emp[i].service_year);
            printf("---------------------------------------\n");
            printf("Employee Appraisal: %f\n",emp[i].appraisal);
            printf("=================================\n");
            printf("\n");

        }
       printf("========================================\n");
        
       return 0;
       }

