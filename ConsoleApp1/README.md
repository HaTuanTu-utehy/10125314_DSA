# Xác định Input/Output
Input: Một mảng số nguyên nums, trong mảng có thể có số âm, số dương hoặc các số bị trùng nhau.

Output: Mảng nums sau khi được sắp xếp theo thứ tự tăng dần (từ nhỏ đến lớn).

Ví dụ:

Input: [5, 2, 3, 1]

Output: [1, 2, 3, 5]


# Xác định giải thuật
Em sử dụng thuật toán Merge Sort (sắp xếp trộn) để giải quyết bài toán.

Ý tưởng của thuật toán là chia mảng ban đầu thành các mảng nhỏ hơn cho đến khi mỗi mảng chỉ còn một phần tử. Sau đó, em tiến hành ghép các mảng nhỏ lại với nhau theo thứ tự từ nhỏ đến lớn.

Thời gian: O(n log n).

Bộ nhớ phụ: O(n).





# Viết mã giả

MergeSort(nums, left, right):

    Nếu left >= right thì kết thúc.

    Tìm vị trí giữa mid.

    Gọi MergeSort(nums, left, mid).
    Gọi MergeSort(nums, mid + 1, right).

    Ghép hai phần mảng đã sắp xếp.

    Sao chép kết quả về mảng nums.

# Viết demo cho 1 array ít nhất 5 phần tử

Mảng ban đầu:

[8, 3, 5, 1, 9, 2]

Chia mảng:

[8, 3, 5] | [1, 9, 2]

[8] | [3, 5] | [1] | [9, 2]

[8] | [3] | [5] | [1] | [9] | [2]

Ghép và sắp xếp:

[3, 5] | [2, 9]
[3, 5, 8] | [1, 2, 9]

[1, 2, 3, 5, 8, 9]













# Viết mã chạy được chương trình

using System;

class Program
{
    static void MergeSort(int[] a, int left, int right)
    {
        if (left >= right) return;

        int mid = (left + right) / 2;

        MergeSort(a, left, mid);
        MergeSort(a, mid + 1, right);

        int[] temp = new int[right - left + 1];
        int i = left, j = mid + 1, k = 0;

        while (i <= mid && j <= right)
        {
            if (a[i] <= a[j])
                temp[k++] = a[i++];
            else
                temp[k++] = a[j++];
        }

        while (i <= mid)
            temp[k++] = a[i++];

        while (j <= right)
            temp[k++] = a[j++];

        for (i = 0; i < temp.Length; i++)
            a[left + i] = temp[i];
    }

    static void Main()
    {
        int[] nums = { 8, 3, 5, 1, 9, 2 };

        MergeSort(nums, 0, nums.Length - 1);

        Console.WriteLine("Mang sau khi sap xep:");

        foreach (int x in nums)
            Console.Write(x + " ");
    }
}










