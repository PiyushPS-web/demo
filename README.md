#include <iostream>
using namespace std;

// Function to Display Array
void traverse(int arr[], int n)
{
    if (n == 0)
    {
        cout << "Array is Empty.\n";
        return;
    }

    cout << "Array Elements: ";
    for (int i = 0; i < n; i++)
    {
        cout << arr[i] << " ";
    }
    cout << endl;
}

// Function to Insert an Element
void insert(int arr[], int &n, int size)
{
    if (n == size)
    {
        cout << "Array is Full.\n";
        return;
    }

    int pos, value;

    cout << "Enter Position (1 to " << n + 1 << "): ";
    cin >> pos;

    if (pos < 1 || pos > n + 1)
    {
        cout << "Invalid Position.\n";
        return;
    }

    cout << "Enter Value: ";
    cin >> value;

    for (int i = n; i >= pos; i--)
    {
        arr[i] = arr[i - 1];
    }

    arr[pos - 1] = value;
    n++;

    cout << "Element Inserted Successfully.\n";
}

// Function to Delete an Element
void deleteElement(int arr[], int &n)
{
    if (n == 0)
    {
        cout << "Array is Empty.\n";
        return;
    }

    int pos;

    cout << "Enter Position to Delete (1 to " << n << "): ";
    cin >> pos;

    if (pos < 1 || pos > n)
    {
        cout << "Invalid Position.\n";
        return;
    }

    for (int i = pos - 1; i < n - 1; i++)
    {
        arr[i] = arr[i + 1];
    }

    n--;

    cout << "Element Deleted Successfully.\n";
}

int main()
{
    int size, n;

    cout << "Enter Maximum Size of Array: ";
    cin >> size;

    int arr[size];

    cout << "Enter Number of Elements: ";
    cin >> n;

    if (n > size)
    {
        cout << "Invalid Number of Elements.\n";
        return 0;
    }

    cout << "Enter Array Elements:\n";
    for (int i = 0; i < n; i++)
    {
        cin >> arr[i];
    }

    int choice;

    do
    {
        cout << "\n========== MENU ==========\n";
        cout << "1. Traverse\n";
        cout << "2. Insert\n";
        cout << "3. Delete\n";
        cout << "4. Exit\n";
        cout << "Enter Choice: ";
        cin >> choice;

        switch (choice)
        {
            case 1:
                traverse(arr, n);
                break;

            case 2:
                insert(arr, n, size);
                break;

            case 3:
                deleteElement(arr, n);
                break;

            case 4:
                cout << "Program Ended.\n";
                break;

            default:
                cout << "Invalid Choice.\n";
        }

    } while (choice != 4);

    return 0;
}
