# bubbleSort

import java.lang.*;
import java.util.Scanner;

class binarySearch
{
        static void bubbleSort(int A[])
        {
            int temp=0;
            for(int i=0;i<A.length;i++)
            {
                for(int j=i+1;j<A.length;j++)
                {
                    if(A[i]>A[j])
                    {
                        temp=A[i];
                        A[i]=A[j];
                        A[j]=temp;
                    }
                }
            }
        }
        public static void main(String s[])
        {
            int A[]= new int[5];
            
            Scanner sc= new Scanner(System.in);
            System.out.print("Enter Array Elements =");
            
            for(int k=0;k<A.length;k++)
            {
                A[k]=sc.nextInt();
            }
            System.out.println("\nARRAY BEFORE SORT : ");
            for(int k=0;k<A.length;k++)
            {
                System.out.print(A[k]+"\t");
            }
            bubbleSort(A);
            
            System.out.println("ARRAY AFTER SORT : ");
            for(int k=0;k<A.length;k++)
            {
                System.out.print(A[k]+"\t");
            } 
        }
}
