Функция вычисления разрядности ******getBitness()****** принимает на
вход два аргумента: длину исходного алфавита (srcAlphabet) и длину
кодового алфавита (codeAlphabet).
``` haxe
void printArr(int** arr, int n, int m)
{
	printf("\nСозданный массив имеет вид: \n\n");

	for (int i = 0; i < n; i++)
	{
		for (int j = 0; j < m; j++)
		{
			printf("%d\t", arr[i][j]);
		}
		printf("\n");
	}
}