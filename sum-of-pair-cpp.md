vector<pair<int, int>> result;
    sort(A, A + N);
    sort(B, B + M);

    int left = 0;
    int right = M - 1;

    while (left < N && right >= 0) {
        int sum = A[left] + B[right];
        if (sum == X) {
            result.push_back(make_pair(A[left], B[right]));
            left++;
            right--;
        } else if (sum < X) {
            left++;
        } else {
            right--;
        }
    }

    return result;