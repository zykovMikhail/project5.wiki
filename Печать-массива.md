Функция печати массива ******printArr()****** принимает на
вход три аргумента: указатель на массив (int** arr), количество строк в массиве (int n) и
количество столбцов в массиве (int m).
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