#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;
int main()
{
	//seed the random number generator using the current time 
	srand(time(0));
	//generate and print three random numbers between 1 and 100
	int randomnumber1 = (rand() % 100) + 1;
	int randomnumber2 = (rand() % 100) + 1;
	int randomnumber3 = (rand() % 100) + 1;
	cout << "print the three number in the order they were generated." << endl;
	cout << "random number 1:" << randomnumber1 << endl;
	cout << "random number 2:" << randomnumber2 << endl;
	cout << "random number 3:" << randomnumber3 << endl;
	cout << "print the three numbers again,but in reverse order" << endl;
	cout << "random mumber 3:" << randomnumber3 << endl;
	cout << "ramdom number 2:" << randomnumber2 << endl;
	cout << "random number 1:" << randomnumber1 << endl;



}
