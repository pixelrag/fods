#include <algorithm>
#include <array>
#include <cctype>
#include <deque>
#include <climits>
#include <cmath>
#include <iostream>
#include <new>
#include <queue>
#include <stack>
#include <string>
#include <utility>
#include <vector>

namespace dsa {

namespace sorting {

// Bubble sort with pass-by-pass output
inline void bubbleSort(std::vector<int>& arr, std::ostream& out = std::cout) {
    const int n = static_cast<int>(arr.size());
    for (int i = 0; i < n - 1; ++i) {
        bool swapped = false;
        for (int j = 0; j < n - i - 1; ++j) {
            if (arr[j] > arr[j + 1]) {
                std::swap(arr[j], arr[j + 1]);
                swapped = true;
            }
        }
        out << "Pass " << i + 1 << ": ";
        for (int value : arr) out << value << ' ';
        out << '\n';
        if (!swapped) break;
    }
}

// Selection sort
inline void selectionSort(std::vector<int>& arr) {
    const int n = static_cast<int>(arr.size());
    for (int i = 0; i < n - 1; ++i) {
        int minIndex = i;
        for (int j = i + 1; j < n; ++j) {
            if (arr[j] < arr[minIndex]) minIndex = j;
        }
        std::swap(arr[i], arr[minIndex]);
    }
}

// Insertion sort
inline void insertionSort(std::vector<int>& arr) {
    const int n = static_cast<int>(arr.size());
    for (int i = 1; i < n; ++i) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            --j;
        }
        arr[j + 1] = key;
    }
}

// Merge sort
inline void mergeParts(std::vector<int>& arr, int left, int mid, int right) {
    std::vector<int> temp;
    temp.reserve(static_cast<std::size_t>(right - left + 1));
    int i = left;
    int j = mid + 1;
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) temp.push_back(arr[i++]);
        else temp.push_back(arr[j++]);
    }
    while (i <= mid) temp.push_back(arr[i++]);
    while (j <= right) temp.push_back(arr[j++]);
    for (int k = 0; k < static_cast<int>(temp.size()); ++k) {
        arr[left + k] = temp[k];
    }
}

inline void mergeSort(std::vector<int>& arr, int left, int right) {
    if (left >= right) return;
    const int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    mergeParts(arr, left, mid, right);
}

inline void mergeSort(std::vector<int>& arr) {
    if (!arr.empty()) mergeSort(arr, 0, static_cast<int>(arr.size()) - 1);
}

// Quick sort with Lomuto partition and pass-by-pass output
inline int partition(std::vector<int>& arr, int low, int high,
                     std::ostream& out = std::cout, int* pass = nullptr) {
    const int pivot = arr[high];
    int i = low - 1;
    for (int j = low; j < high; ++j) {
        if (arr[j] <= pivot) {
            ++i;
            std::swap(arr[i], arr[j]);
        }
    }
    std::swap(arr[i + 1], arr[high]);
    if (pass != nullptr) {
        ++(*pass);
        out << "Partition Pass " << *pass << " (Pivot = " << pivot << "): ";
        for (int value : arr) out << value << ' ';
        out << '\n';
    }
    return i + 1;
}

inline void quickSort(std::vector<int>& arr, int low, int high,
                      std::ostream& out, int* pass) {
    if (low < high) {
        const int pivotIndex = partition(arr, low, high, out, pass);
        quickSort(arr, low, pivotIndex - 1, out, pass);
        quickSort(arr, pivotIndex + 1, high, out, pass);
    }
}

inline void quickSort(std::vector<int>& arr, std::ostream& out = std::cout) {
    int pass = 0;
    if (!arr.empty()) quickSort(arr, 0, static_cast<int>(arr.size()) - 1, out, &pass);
}

// Quick sort using Hoare partition and a middle-element pivot
inline int hoarePartition(std::vector<int>& arr, int low, int high) {
    const int pivot = arr[low + (high - low) / 2];
    int i = low - 1;
    int j = high + 1;
    while (true) {
        do { ++i; } while (arr[i] < pivot);
        do { --j; } while (arr[j] > pivot);
        if (i >= j) return j;
        std::swap(arr[i], arr[j]);
    }
}

inline void quickSortHoare(std::vector<int>& arr, int low, int high) {
    if (low < high) {
        const int p = hoarePartition(arr, low, high);
        quickSortHoare(arr, low, p);
        quickSortHoare(arr, p + 1, high);
    }
}

inline void quickSortHoare(std::vector<int>& arr) {
    if (!arr.empty()) quickSortHoare(arr, 0, static_cast<int>(arr.size()) - 1);
}

}

namespace searching {

// Linear search
inline int linearSearch(const std::vector<int>& arr, int key) {
    for (int i = 0; i < static_cast<int>(arr.size()); ++i) {
        if (arr[i] == key) return i;
    }
    return -1;
}

// Binary search for an ascending sorted array
inline int binarySearch(const std::vector<int>& arr, int key) {
    int low = 0;
    int high = static_cast<int>(arr.size()) - 1;
    while (low <= high) {
        const int mid = low + (high - low) / 2;
        if (arr[mid] == key) return mid;
        if (arr[mid] < key) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}

}

namespace arrays {

// One-dimensional array CRUD operations
class Array1D {
    static constexpr int capacity = 100;
    int data[capacity]{};
    int size_ = 0;

public:
    int size() const { return size_; }
    bool empty() const { return size_ == 0; }
    bool full() const { return size_ == capacity; }

    void display(std::ostream& out = std::cout) const {
        if (empty()) {
            out << "Array is empty\n";
            return;
        }
        for (int i = 0; i < size_; ++i) out << data[i] << ' ';
        out << '\n';
    }

    bool insert(int pos, int value) {
        if (full() || pos < 0 || pos > size_) return false;
        for (int i = size_; i > pos; --i) data[i] = data[i - 1];
        data[pos] = value;
        ++size_;
        return true;
    }

    bool erase(int pos) {
        if (pos < 0 || pos >= size_) return false;
        for (int i = pos; i < size_ - 1; ++i) data[i] = data[i + 1];
        --size_;
        return true;
    }

    int search(int value) const {
        for (int i = 0; i < size_; ++i) {
            if (data[i] == value) return i;
        }
        return -1;
    }

    bool update(int pos, int value) {
        if (pos < 0 || pos >= size_) return false;
        data[pos] = value;
        return true;
    }

    int at(int pos) const {
        if (pos < 0 || pos >= size_) throw std::out_of_range("Array index out of range");
        return data[pos];
    }
};

// Two-dimensional matrix traversal, update, and row/column sums
using Matrix = std::vector<std::vector<int>>;

inline bool isRectangular(const Matrix& matrix) {
    if (matrix.empty()) return true;
    const std::size_t cols = matrix.front().size();
    for (const auto& row : matrix) {
        if (row.size() != cols) return false;
    }
    return true;
}

inline void displayMatrix(const Matrix& matrix, std::ostream& out = std::cout) {
    for (const auto& row : matrix) {
        for (int value : row) out << value << ' ';
        out << '\n';
    }
}

inline bool updateMatrix(Matrix& matrix, int row, int col, int value) {
    if (!isRectangular(matrix) || row < 0 || col < 0 ||
        row >= static_cast<int>(matrix.size()) ||
        col >= static_cast<int>(matrix.front().size())) return false;
    matrix[row][col] = value;
    return true;
}

inline std::vector<long long> rowSums(const Matrix& matrix) {
    if (!isRectangular(matrix)) throw std::invalid_argument("Matrix must be rectangular");
    std::vector<long long> sums(matrix.size(), 0);
    for (std::size_t i = 0; i < matrix.size(); ++i) {
        for (int value : matrix[i]) sums[i] += value;
    }
    return sums;
}

inline std::vector<long long> columnSums(const Matrix& matrix) {
    if (!isRectangular(matrix)) throw std::invalid_argument("Matrix must be rectangular");
    const std::size_t cols = matrix.empty() ? 0 : matrix.front().size();
    std::vector<long long> sums(cols, 0);
    for (const auto& row : matrix) {
        for (std::size_t j = 0; j < cols; ++j) sums[j] += row[j];
    }
    return sums;
}

// Sparse matrix conversion to triplet representation
struct Triplet {
    int row;
    int col;
    int value;
};

struct SparseMatrix {
    int rows = 0;
    int cols = 0;
    std::vector<Triplet> terms;
};

inline SparseMatrix toSparseTriplets(const Matrix& matrix) {
    if (!isRectangular(matrix)) throw std::invalid_argument("Matrix must be rectangular");
    SparseMatrix sparse;
    sparse.rows = static_cast<int>(matrix.size());
    sparse.cols = matrix.empty() ? 0 : static_cast<int>(matrix.front().size());
    for (int i = 0; i < sparse.rows; ++i) {
        for (int j = 0; j < sparse.cols; ++j) {
            if (matrix[i][j] != 0) sparse.terms.push_back({i, j, matrix[i][j]});
        }
    }
    return sparse;
}

inline void displaySparseTriplets(const SparseMatrix& sparse, std::ostream& out = std::cout) {
    out << sparse.rows << ' ' << sparse.cols << ' ' << sparse.terms.size() << '\n';
    out << "Row Column Value\n";
    for (const auto& term : sparse.terms) {
        out << term.row << ' ' << term.col << ' ' << term.value << '\n';
    }
}

}

namespace stacks {

// Stack implementation using a fixed-size array
template <std::size_t Capacity = 100>
class ArrayStack {
    std::array<int, Capacity> data{};
    int top_ = -1;

public:
    bool isEmpty() const { return top_ == -1; }
    bool isFull() const { return top_ == static_cast<int>(Capacity) - 1; }
    int size() const { return top_ + 1; }

    bool push(int value) {
        if (isFull()) return false;
        data[++top_] = value;
        return true;
    }

    bool pop(int& value) {
        if (isEmpty()) return false;
        value = data[top_--];
        return true;
    }

    bool peek(int& value) const {
        if (isEmpty()) return false;
        value = data[top_];
        return true;
    }

    void display(std::ostream& out = std::cout) const {
        if (isEmpty()) {
            out << "Stack is empty\n";
            return;
        }
        for (int i = top_; i >= 0; --i) out << data[i] << '\n';
    }
};

// Stack implementation using a linked list
class LinkedStack {
    struct Node {
        int data;
        Node* next;
        explicit Node(int value) : data(value), next(nullptr) {}
    };

    Node* top_ = nullptr;
    int count_ = 0;

public:
    LinkedStack() = default;
    LinkedStack(const LinkedStack&) = delete;
    LinkedStack& operator=(const LinkedStack&) = delete;

    bool isEmpty() const { return top_ == nullptr; }
    int size() const { return count_; }

    bool push(int value) {
        Node* node = new (std::nothrow) Node(value);
        if (node == nullptr) return false;
        node->next = top_;
        top_ = node;
        ++count_;
        return true;
    }

    bool pop(int& value) {
        if (isEmpty()) return false;
        Node* temp = top_;
        value = temp->data;
        top_ = top_->next;
        delete temp;
        --count_;
        return true;
    }

    bool peek(int& value) const {
        if (isEmpty()) return false;
        value = top_->data;
        return true;
    }

    void display(std::ostream& out = std::cout) const {
        if (isEmpty()) {
            out << "Stack is empty\n";
            return;
        }
        for (Node* current = top_; current != nullptr; current = current->next) {
            out << current->data << '\n';
        }
    }

    ~LinkedStack() {
        while (top_ != nullptr) {
            Node* temp = top_;
            top_ = top_->next;
            delete temp;
        }
    }
};

// Postfix expression evaluation for single-digit non-negative operands
inline int evaluatePostfix(const std::string& expression) {
    std::stack<int> values;
    for (char ch : expression) {
        if (std::isspace(static_cast<unsigned char>(ch))) continue;
        if (std::isdigit(static_cast<unsigned char>(ch))) {
            values.push(ch - '0');
            continue;
        }
        if (values.size() < 2) throw std::invalid_argument("Invalid postfix expression");
        const int b = values.top(); values.pop();
        const int a = values.top(); values.pop();
        switch (ch) {
            case '+': values.push(a + b); break;
            case '-': values.push(a - b); break;
            case '*': values.push(a * b); break;
            case '/':
                if (b == 0) throw std::domain_error("Division by zero");
                values.push(a / b);
                break;
            case '%':
                if (b == 0) throw std::domain_error("Modulo by zero");
                values.push(a % b);
                break;
            default: throw std::invalid_argument("Unsupported postfix operator");
        }
    }
    if (values.size() != 1) throw std::invalid_argument("Invalid postfix expression");
    return values.top();
}

// Infix to postfix conversion for single-character operands
inline int precedence(char op) {
    if (op == '^') return 3;
    if (op == '*' || op == '/' || op == '%') return 2;
    if (op == '+' || op == '-') return 1;
    return 0;
}

inline bool isOperator(char ch) {
    return ch == '+' || ch == '-' || ch == '*' ||
           ch == '/' || ch == '%' || ch == '^';
}

inline std::string infixToPostfix(const std::string& infix) {
    std::stack<char> operators;
    std::string postfix;
    for (char ch : infix) {
        if (std::isspace(static_cast<unsigned char>(ch))) continue;
        if (std::isalnum(static_cast<unsigned char>(ch))) {
            postfix += ch;
        } else if (ch == '(') {
            operators.push(ch);
        } else if (ch == ')') {
            while (!operators.empty() && operators.top() != '(') {
                postfix += operators.top();
                operators.pop();
            }
            if (operators.empty()) throw std::invalid_argument("Mismatched parentheses");
            operators.pop();
        } else if (isOperator(ch)) {
            while (!operators.empty() && operators.top() != '(' &&
                   (precedence(operators.top()) > precedence(ch) ||
                    (precedence(operators.top()) == precedence(ch) && ch != '^'))) {
                postfix += operators.top();
                operators.pop();
            }
            operators.push(ch);
        } else {
            throw std::invalid_argument("Invalid character in infix expression");
        }
    }
    while (!operators.empty()) {
        if (operators.top() == '(') throw std::invalid_argument("Mismatched parentheses");
        postfix += operators.top();
        operators.pop();
    }
    return postfix;
}

// Factorial using recursion to illustrate the function call stack
inline unsigned long long factorialRecursive(unsigned int n) {
    if (n <= 1) return 1;
    return n * factorialRecursive(n - 1);
}

}

namespace queues {

// Linear queue implementation using a fixed-size array
template <std::size_t Capacity = 100>
class LinearArrayQueue {
    std::array<int, Capacity> data{};
    int front_ = -1;
    int rear_ = -1;

public:
    bool isEmpty() const { return front_ == -1; }
    bool isFull() const { return rear_ == static_cast<int>(Capacity) - 1; }

    bool enqueue(int value) {
        if (isFull()) return false;
        if (isEmpty()) front_ = 0;
        data[++rear_] = value;
        return true;
    }

    bool dequeue(int& value) {
        if (isEmpty()) return false;
        value = data[front_++];
        if (front_ > rear_) front_ = rear_ = -1;
        return true;
    }

    bool peek(int& value) const {
        if (isEmpty()) return false;
        value = data[front_];
        return true;
    }

    void display(std::ostream& out = std::cout) const {
        if (isEmpty()) {
            out << "Queue is empty\n";
            return;
        }
        for (int i = front_; i <= rear_; ++i) out << data[i] << ' ';
        out << '\n';
    }
};

// Queue implementation using a linked list
class LinkedQueue {
    struct Node {
        int data;
        Node* next;
        explicit Node(int value) : data(value), next(nullptr) {}
    };

    Node* front_ = nullptr;
    Node* rear_ = nullptr;
    int count_ = 0;

public:
    LinkedQueue() = default;
    LinkedQueue(const LinkedQueue&) = delete;
    LinkedQueue& operator=(const LinkedQueue&) = delete;

    bool isEmpty() const { return front_ == nullptr; }
    int size() const { return count_; }

    bool enqueue(int value) {
        Node* node = new (std::nothrow) Node(value);
        if (node == nullptr) return false;
        if (rear_ == nullptr) front_ = rear_ = node;
        else {
            rear_->next = node;
            rear_ = node;
        }
        ++count_;
        return true;
    }

    bool dequeue(int& value) {
        if (isEmpty()) return false;
        Node* temp = front_;
        value = temp->data;
        front_ = front_->next;
        if (front_ == nullptr) rear_ = nullptr;
        delete temp;
        --count_;
        return true;
    }

    bool peek(int& value) const {
        if (isEmpty()) return false;
        value = front_->data;
        return true;
    }

    void display(std::ostream& out = std::cout) const {
        if (isEmpty()) {
            out << "Queue is empty\n";
            return;
        }
        for (Node* current = front_; current != nullptr; current = current->next) {
            out << current->data << ' ';
        }
        out << '\n';
    }

    ~LinkedQueue() {
        while (front_ != nullptr) {
            Node* temp = front_;
            front_ = front_->next;
            delete temp;
        }
        rear_ = nullptr;
    }
};

// Circular queue implementation using an array
 template <std::size_t Capacity = 5>
class CircularArrayQueue {
    std::array<int, Capacity> data{};
    int front_ = -1;
    int rear_ = -1;

public:
    bool isEmpty() const { return front_ == -1; }
    bool isFull() const { return (rear_ + 1) % static_cast<int>(Capacity) == front_; }

    bool enqueue(int value) {
        if (isFull()) return false;
        if (isEmpty()) front_ = rear_ = 0;
        else rear_ = (rear_ + 1) % static_cast<int>(Capacity);
        data[rear_] = value;
        return true;
    }

    bool dequeue(int& value) {
        if (isEmpty()) return false;
        value = data[front_];
        if (front_ == rear_) front_ = rear_ = -1;
        else front_ = (front_ + 1) % static_cast<int>(Capacity);
        return true;
    }

    bool peek(int& value) const {
        if (isEmpty()) return false;
        value = data[front_];
        return true;
    }

    void display(std::ostream& out = std::cout) const {
        if (isEmpty()) {
            out << "Queue is empty\n";
            return;
        }
        int i = front_;
        while (true) {
            out << data[i] << ' ';
            if (i == rear_) break;
            i = (i + 1) % static_cast<int>(Capacity);
        }
        out << '\n';
    }
};

// Priority queue using a sorted fixed-size array; larger priority is served first
 template <std::size_t Capacity = 5>
class SortedArrayPriorityQueue {
    struct Item {
        int data;
        int priority;
    };
    std::array<Item, Capacity> items{};
    int count_ = 0;

public:
    bool isEmpty() const { return count_ == 0; }
    bool isFull() const { return count_ == static_cast<int>(Capacity); }

    bool enqueue(int value, int priority) {
        if (isFull()) return false;
        int i = count_ - 1;
        while (i >= 0 && items[i].priority > priority) {
            items[i + 1] = items[i];
            --i;
        }
        items[i + 1] = {value, priority};
        ++count_;
        return true;
    }

    bool dequeue(int& value, int& priority) {
        if (isEmpty()) return false;
        value = items[count_ - 1].data;
        priority = items[count_ - 1].priority;
        --count_;
        return true;
    }

    bool peek(int& value, int& priority) const {
        if (isEmpty()) return false;
        value = items[count_ - 1].data;
        priority = items[count_ - 1].priority;
        return true;
    }

    void display(std::ostream& out = std::cout) const {
        if (isEmpty()) {
            out << "Priority queue is empty\n";
            return;
        }
        for (int i = count_ - 1; i >= 0; --i) {
            out << "Data: " << items[i].data
                << " Priority: " << items[i].priority << '\n';
        }
    }
};

// Double-ended queue using a circular array
 template <std::size_t Capacity = 5>
class ArrayDeque {
    std::array<int, Capacity> data{};
    int front_ = 0;
    int rear_ = -1;
    int count_ = 0;

public:
    bool isEmpty() const { return count_ == 0; }
    bool isFull() const { return count_ == static_cast<int>(Capacity); }
    int size() const { return count_; }

    bool pushFront(int value) {
        if (isFull()) return false;
        if (isEmpty()) front_ = rear_ = 0;
        else front_ = (front_ - 1 + static_cast<int>(Capacity)) % static_cast<int>(Capacity);
        data[front_] = value;
        ++count_;
        return true;
    }

    bool pushBack(int value) {
        if (isFull()) return false;
        if (isEmpty()) front_ = rear_ = 0;
        else rear_ = (rear_ + 1) % static_cast<int>(Capacity);
        data[rear_] = value;
        ++count_;
        return true;
    }

    bool popFront(int& value) {
        if (isEmpty()) return false;
        value = data[front_];
        if (count_ == 1) {
            front_ = 0;
            rear_ = -1;
            count_ = 0;
            return true;
        }
        front_ = (front_ + 1) % static_cast<int>(Capacity);
        --count_;
        return true;
    }

    bool popBack(int& value) {
        if (isEmpty()) return false;
        value = data[rear_];
        if (count_ == 1) {
            front_ = 0;
            rear_ = -1;
            count_ = 0;
            return true;
        }
        rear_ = (rear_ - 1 + static_cast<int>(Capacity)) % static_cast<int>(Capacity);
        --count_;
        return true;
    }

    bool getFront(int& value) const {
        if (isEmpty()) return false;
        value = data[front_];
        return true;
    }

    bool getBack(int& value) const {
        if (isEmpty()) return false;
        value = data[rear_];
        return true;
    }

    void display(std::ostream& out = std::cout) const {
        if (isEmpty()) {
            out << "Deque is empty\n";
            return;
        }
        int i = front_;
        for (int j = 0; j < count_; ++j) {
            out << data[i] << ' ';
            i = (i + 1) % static_cast<int>(Capacity);
        }
        out << '\n';
    }
};

// C++ STL max-priority-queue operations
class STLMaxPriorityQueue {
    std::priority_queue<int> data_;
public:
    void push(int value) { data_.push(value); }
    bool pop(int& value) {
        if (data_.empty()) return false;
        value = data_.top();
        data_.pop();
        return true;
    }
    bool top(int& value) const {
        if (data_.empty()) return false;
        value = data_.top();
        return true;
    }
    bool empty() const { return data_.empty(); }
};

// C++ STL min-priority-queue operations
class STLMinPriorityQueue {
    std::priority_queue<int, std::vector<int>, std::greater<int>> data_;
public:
    void push(int value) { data_.push(value); }
    bool pop(int& value) {
        if (data_.empty()) return false;
        value = data_.top();
        data_.pop();
        return true;
    }
    bool top(int& value) const {
        if (data_.empty()) return false;
        value = data_.top();
        return true;
    }
    bool empty() const { return data_.empty(); }
};

// C++ STL deque operations
class STLDeque {
    std::deque<int> data_;
public:
    void pushFront(int value) { data_.push_front(value); }
    void pushBack(int value) { data_.push_back(value); }
    bool popFront(int& value) {
        if (data_.empty()) return false;
        value = data_.front();
        data_.pop_front();
        return true;
    }
    bool popBack(int& value) {
        if (data_.empty()) return false;
        value = data_.back();
        data_.pop_back();
        return true;
    }
    bool front(int& value) const {
        if (data_.empty()) return false;
        value = data_.front();
        return true;
    }
    bool back(int& value) const {
        if (data_.empty()) return false;
        value = data_.back();
        return true;
    }
    bool empty() const { return data_.empty(); }
    std::size_t size() const { return data_.size(); }
};

}

namespace linked_lists {

// Singly linked list with insertion, deletion, traversal, search, and cleanup
class SinglyLinkedList {
    struct Node {
        int data;
        Node* next;
        explicit Node(int value) : data(value), next(nullptr) {}
    };
    Node* head_ = nullptr;

public:
    SinglyLinkedList() = default;
    SinglyLinkedList(const SinglyLinkedList&) = delete;
    SinglyLinkedList& operator=(const SinglyLinkedList&) = delete;

    bool empty() const { return head_ == nullptr; }

    void insertBeginning(int value) {
        Node* node = new Node(value);
        node->next = head_;
        head_ = node;
    }

    void insertEnd(int value) {
        Node* node = new Node(value);
        if (head_ == nullptr) {
            head_ = node;
            return;
        }
        Node* temp = head_;
        while (temp->next != nullptr) temp = temp->next;
        temp->next = node;
    }

    bool insertAtPosition(int pos, int value) {
        if (pos < 0) return false;
        if (pos == 0) {
            insertBeginning(value);
            return true;
        }
        Node* temp = head_;
        for (int i = 0; i < pos - 1 && temp != nullptr; ++i) temp = temp->next;
        if (temp == nullptr) return false;
        Node* node = new Node(value);
        node->next = temp->next;
        temp->next = node;
        return true;
    }

    bool deleteBeginning() {
        if (head_ == nullptr) return false;
        Node* temp = head_;
        head_ = head_->next;
        delete temp;
        return true;
    }

    bool deleteEnd() {
        if (head_ == nullptr) return false;
        if (head_->next == nullptr) {
            delete head_;
            head_ = nullptr;
            return true;
        }
        Node* temp = head_;
        while (temp->next->next != nullptr) temp = temp->next;
        delete temp->next;
        temp->next = nullptr;
        return true;
    }

    bool deleteAtPosition(int pos) {
        if (pos < 0 || head_ == nullptr) return false;
        if (pos == 0) return deleteBeginning();
        Node* temp = head_;
        for (int i = 0; i < pos - 1 && temp != nullptr; ++i) temp = temp->next;
        if (temp == nullptr || temp->next == nullptr) return false;
        Node* victim = temp->next;
        temp->next = victim->next;
        delete victim;
        return true;
    }

    int search(int key) const {
        int pos = 0;
        for (Node* temp = head_; temp != nullptr; temp = temp->next, ++pos) {
            if (temp->data == key) return pos;
        }
        return -1;
    }

    void display(std::ostream& out = std::cout) const {
        out << "HEAD -> ";
        for (Node* temp = head_; temp != nullptr; temp = temp->next) {
            out << temp->data << " -> ";
        }
        out << "NULL\n";
    }

    ~SinglyLinkedList() {
        while (head_ != nullptr) {
            Node* temp = head_;
            head_ = head_->next;
            delete temp;
        }
    }
};

// Doubly linked list with head and tail pointers
class DoublyLinkedList {
    struct Node {
        int data;
        Node* prev;
        Node* next;
        explicit Node(int value) : data(value), prev(nullptr), next(nullptr) {}
    };
    Node* head_ = nullptr;
    Node* tail_ = nullptr;
    int size_ = 0;

public:
    DoublyLinkedList() = default;
    DoublyLinkedList(const DoublyLinkedList&) = delete;
    DoublyLinkedList& operator=(const DoublyLinkedList&) = delete;

    bool empty() const { return head_ == nullptr; }
    int size() const { return size_; }

    void insertBeginning(int value) {
        Node* node = new Node(value);
        node->next = head_;
        if (head_ != nullptr) head_->prev = node;
        else tail_ = node;
        head_ = node;
        ++size_;
    }

    void insertEnd(int value) {
        Node* node = new Node(value);
        node->prev = tail_;
        if (tail_ != nullptr) tail_->next = node;
        else head_ = node;
        tail_ = node;
        ++size_;
    }

    bool insertAtPosition(int pos, int value) {
        if (pos < 0 || pos > size_) return false;
        if (pos == 0) {
            insertBeginning(value);
            return true;
        }
        if (pos == size_) {
            insertEnd(value);
            return true;
        }
        Node* current = head_;
        for (int i = 0; i < pos; ++i) current = current->next;
        Node* node = new Node(value);
        node->prev = current->prev;
        node->next = current;
        current->prev->next = node;
        current->prev = node;
        ++size_;
        return true;
    }

    bool deleteBeginning() {
        if (head_ == nullptr) return false;
        Node* temp = head_;
        head_ = head_->next;
        if (head_ != nullptr) head_->prev = nullptr;
        else tail_ = nullptr;
        delete temp;
        --size_;
        return true;
    }

    bool deleteEnd() {
        if (tail_ == nullptr) return false;
        Node* temp = tail_;
        tail_ = tail_->prev;
        if (tail_ != nullptr) tail_->next = nullptr;
        else head_ = nullptr;
        delete temp;
        --size_;
        return true;
    }

    bool deleteAtPosition(int pos) {
        if (pos < 0 || pos >= size_) return false;
        if (pos == 0) return deleteBeginning();
        if (pos == size_ - 1) return deleteEnd();
        Node* current = head_;
        for (int i = 0; i < pos; ++i) current = current->next;
        current->prev->next = current->next;
        current->next->prev = current->prev;
        delete current;
        --size_;
        return true;
    }

    int search(int key) const {
        int pos = 0;
        for (Node* temp = head_; temp != nullptr; temp = temp->next, ++pos) {
            if (temp->data == key) return pos;
        }
        return -1;
    }

    void displayForward(std::ostream& out = std::cout) const {
        for (Node* temp = head_; temp != nullptr; temp = temp->next) out << temp->data << ' ';
        out << '\n';
    }

    void displayBackward(std::ostream& out = std::cout) const {
        for (Node* temp = tail_; temp != nullptr; temp = temp->prev) out << temp->data << ' ';
        out << '\n';
    }

    ~DoublyLinkedList() {
        while (head_ != nullptr) {
            Node* temp = head_;
            head_ = head_->next;
            delete temp;
        }
        tail_ = nullptr;
    }
};

// Circular singly linked list with head and tail pointers
class CircularSinglyLinkedList {
    struct Node {
        int data;
        Node* next;
        explicit Node(int value) : data(value), next(nullptr) {}
    };
    Node* head_ = nullptr;
    Node* tail_ = nullptr;
    int size_ = 0;

public:
    CircularSinglyLinkedList() = default;
    CircularSinglyLinkedList(const CircularSinglyLinkedList&) = delete;
    CircularSinglyLinkedList& operator=(const CircularSinglyLinkedList&) = delete;

    bool empty() const { return head_ == nullptr; }
    int size() const { return size_; }

    void insertBeginning(int value) {
        Node* node = new Node(value);
        if (empty()) {
            head_ = tail_ = node;
            node->next = head_;
        } else {
            node->next = head_;
            head_ = node;
            tail_->next = head_;
        }
        ++size_;
    }

    void insertEnd(int value) {
        Node* node = new Node(value);
        if (empty()) {
            head_ = tail_ = node;
            node->next = head_;
        } else {
            node->next = head_;
            tail_->next = node;
            tail_ = node;
        }
        ++size_;
    }

    bool insertAtPosition(int pos, int value) {
        if (pos < 0 || pos > size_) return false;
        if (pos == 0) {
            insertBeginning(value);
            return true;
        }
        if (pos == size_) {
            insertEnd(value);
            return true;
        }
        Node* temp = head_;
        for (int i = 0; i < pos - 1; ++i) temp = temp->next;
        Node* node = new Node(value);
        node->next = temp->next;
        temp->next = node;
        ++size_;
        return true;
    }

    bool deleteBeginning() {
        if (empty()) return false;
        Node* temp = head_;
        if (head_ == tail_) head_ = tail_ = nullptr;
        else {
            head_ = head_->next;
            tail_->next = head_;
        }
        delete temp;
        --size_;
        return true;
    }

    bool deleteEnd() {
        if (empty()) return false;
        if (head_ == tail_) {
            delete head_;
            head_ = tail_ = nullptr;
            --size_;
            return true;
        }
        Node* temp = head_;
        while (temp->next != tail_) temp = temp->next;
        delete tail_;
        tail_ = temp;
        tail_->next = head_;
        --size_;
        return true;
    }

    bool deleteAtPosition(int pos) {
        if (pos < 0 || pos >= size_) return false;
        if (pos == 0) return deleteBeginning();
        if (pos == size_ - 1) return deleteEnd();
        Node* temp = head_;
        for (int i = 0; i < pos - 1; ++i) temp = temp->next;
        Node* victim = temp->next;
        temp->next = victim->next;
        delete victim;
        --size_;
        return true;
    }

    int search(int key) const {
        if (empty()) return -1;
        Node* temp = head_;
        int pos = 0;
        do {
            if (temp->data == key) return pos;
            temp = temp->next;
            ++pos;
        } while (temp != head_);
        return -1;
    }

    void display(std::ostream& out = std::cout) const {
        if (empty()) {
            out << "List is empty\n";
            return;
        }
        Node* temp = head_;
        out << "HEAD -> ";
        do {
            out << temp->data << " -> ";
            temp = temp->next;
        } while (temp != head_);
        out << "(HEAD)\n";
    }

    ~CircularSinglyLinkedList() {
        if (head_ == nullptr) return;
        tail_->next = nullptr;
        while (head_ != nullptr) {
            Node* temp = head_;
            head_ = head_->next;
            delete temp;
        }
        tail_ = nullptr;
    }
};

}

namespace polynomials {

// Polynomial representation using a doubly linked list, with addition and multiplication
class PolynomialDLL {
    struct Node {
        long long coeff;
        int exp;
        Node* prev;
        Node* next;
        Node(long long c, int e) : coeff(c), exp(e), prev(nullptr), next(nullptr) {}
    };

    Node* head_ = nullptr;
    Node* tail_ = nullptr;

    void clear() {
        Node* current = head_;
        while (current != nullptr) {
            Node* nextNode = current->next;
            delete current;
            current = nextNode;
        }
        head_ = tail_ = nullptr;
    }

    void appendTerm(long long coeff, int exp) {
        if (coeff == 0) return;
        Node* node = new Node(coeff, exp);
        node->prev = tail_;
        if (tail_ != nullptr) tail_->next = node;
        else head_ = node;
        tail_ = node;
    }

public:
    PolynomialDLL() = default;
    PolynomialDLL(const PolynomialDLL&) = delete;
    PolynomialDLL& operator=(const PolynomialDLL&) = delete;

    void insertTerm(long long coeff, int exp) {
        if (coeff == 0) return;
        Node* current = head_;
        while (current != nullptr && current->exp > exp) current = current->next;
        if (current != nullptr && current->exp == exp) {
            current->coeff += coeff;
            if (current->coeff == 0) {
                if (current->prev != nullptr) current->prev->next = current->next;
                else head_ = current->next;
                if (current->next != nullptr) current->next->prev = current->prev;
                else tail_ = current->prev;
                delete current;
            }
            return;
        }
        Node* node = new Node(coeff, exp);
        if (current == nullptr) {
            node->prev = tail_;
            if (tail_ != nullptr) tail_->next = node;
            else head_ = node;
            tail_ = node;
        } else {
            node->next = current;
            node->prev = current->prev;
            if (current->prev != nullptr) current->prev->next = node;
            else head_ = node;
            current->prev = node;
        }
    }

    void add(const PolynomialDLL& a, const PolynomialDLL& b) {
        if (this == &a || this == &b) throw std::invalid_argument("Result polynomial must be separate from inputs");
        clear();
        Node* p = a.head_;
        Node* q = b.head_;
        while (p != nullptr && q != nullptr) {
            if (p->exp > q->exp) {
                appendTerm(p->coeff, p->exp);
                p = p->next;
            } else if (q->exp > p->exp) {
                appendTerm(q->coeff, q->exp);
                q = q->next;
            } else {
                appendTerm(p->coeff + q->coeff, p->exp);
                p = p->next;
                q = q->next;
            }
        }
        while (p != nullptr) {
            appendTerm(p->coeff, p->exp);
            p = p->next;
        }
        while (q != nullptr) {
            appendTerm(q->coeff, q->exp);
            q = q->next;
        }
    }

    void multiply(const PolynomialDLL& a, const PolynomialDLL& b) {
        if (this == &a || this == &b) throw std::invalid_argument("Result polynomial must be separate from inputs");
        clear();
        for (Node* p = a.head_; p != nullptr; p = p->next) {
            for (Node* q = b.head_; q != nullptr; q = q->next) {
                insertTerm(p->coeff * q->coeff, p->exp + q->exp);
            }
        }
    }

    void display(std::ostream& out = std::cout) const {
        if (head_ == nullptr) {
            out << "0\n";
            return;
        }
        bool first = true;
        for (Node* current = head_; current != nullptr; current = current->next) {
            const long long magnitude = current->coeff < 0 ? -current->coeff : current->coeff;
            if (first) {
                if (current->coeff < 0) out << '-';
            } else {
                out << (current->coeff < 0 ? " - " : " + ");
            }
            if (current->exp == 0 || magnitude != 1) out << magnitude;
            if (current->exp > 0) {
                out << 'x';
                if (current->exp > 1) out << '^' << current->exp;
            }
            first = false;
        }
        out << '\n';
    }

    ~PolynomialDLL() { clear(); }
};

}

namespace trees {

// General binary tree with level-order insertion, search, deletion, and traversals
class BinaryTree {
    struct Node {
        int data;
        Node* left;
        Node* right;
        explicit Node(int value) : data(value), left(nullptr), right(nullptr) {}
    };
    Node* root_ = nullptr;

    void inorderImpl(Node* node, std::ostream& out) const {
        if (node == nullptr) return;
        inorderImpl(node->left, out);
        out << node->data << ' ';
        inorderImpl(node->right, out);
    }

    void preorderImpl(Node* node, std::ostream& out) const {
        if (node == nullptr) return;
        out << node->data << ' ';
        preorderImpl(node->left, out);
        preorderImpl(node->right, out);
    }

    void postorderImpl(Node* node, std::ostream& out) const {
        if (node == nullptr) return;
        postorderImpl(node->left, out);
        postorderImpl(node->right, out);
        out << node->data << ' ';
    }

    int countImpl(Node* node) const {
        if (node == nullptr) return 0;
        return 1 + countImpl(node->left) + countImpl(node->right);
    }

    int heightImpl(Node* node) const {
        if (node == nullptr) return -1;
        return 1 + std::max(heightImpl(node->left), heightImpl(node->right));
    }

    void destroy(Node* node) {
        if (node == nullptr) return;
        destroy(node->left);
        destroy(node->right);
        delete node;
    }

public:
    BinaryTree() = default;
    BinaryTree(const BinaryTree&) = delete;
    BinaryTree& operator=(const BinaryTree&) = delete;

    bool empty() const { return root_ == nullptr; }

    void insertLevelOrder(int value) {
        Node* newNode = new Node(value);
        if (root_ == nullptr) {
            root_ = newNode;
            return;
        }
        std::queue<Node*> q;
        q.push(root_);
        while (!q.empty()) {
            Node* current = q.front();
            q.pop();
            if (current->left == nullptr) {
                current->left = newNode;
                return;
            }
            q.push(current->left);
            if (current->right == nullptr) {
                current->right = newNode;
                return;
            }
            q.push(current->right);
        }
    }

    bool search(int key) const {
        if (root_ == nullptr) return false;
        std::queue<Node*> q;
        q.push(root_);
        while (!q.empty()) {
            Node* current = q.front();
            q.pop();
            if (current->data == key) return true;
            if (current->left != nullptr) q.push(current->left);
            if (current->right != nullptr) q.push(current->right);
        }
        return false;
    }

    bool update(int oldValue, int newValue) {
        if (root_ == nullptr) return false;
        std::queue<Node*> q;
        q.push(root_);
        while (!q.empty()) {
            Node* current = q.front();
            q.pop();
            if (current->data == oldValue) {
                current->data = newValue;
                return true;
            }
            if (current->left != nullptr) q.push(current->left);
            if (current->right != nullptr) q.push(current->right);
        }
        return false;
    }

    bool deleteValue(int key) {
        if (root_ == nullptr) return false;
        std::queue<std::pair<Node*, Node*>> q;
        q.push({root_, nullptr});
        Node* target = nullptr;
        Node* deepest = nullptr;
        Node* deepestParent = nullptr;
        while (!q.empty()) {
            Node* current = q.front().first;
            Node* parent = q.front().second;
            q.pop();
            if (target == nullptr && current->data == key) target = current;
            deepest = current;
            deepestParent = parent;
            if (current->left != nullptr) q.push({current->left, current});
            if (current->right != nullptr) q.push({current->right, current});
        }
        if (target == nullptr) return false;
        if (target != deepest) target->data = deepest->data;
        if (deepestParent == nullptr) root_ = nullptr;
        else if (deepestParent->left == deepest) deepestParent->left = nullptr;
        else deepestParent->right = nullptr;
        delete deepest;
        return true;
    }

    void inorder(std::ostream& out = std::cout) const {
        inorderImpl(root_, out);
        out << '\n';
    }

    void preorder(std::ostream& out = std::cout) const {
        preorderImpl(root_, out);
        out << '\n';
    }

    void postorder(std::ostream& out = std::cout) const {
        postorderImpl(root_, out);
        out << '\n';
    }

    void levelOrder(std::ostream& out = std::cout) const {
        if (root_ == nullptr) {
            out << "Tree is empty\n";
            return;
        }
        std::queue<Node*> q;
        q.push(root_);
        while (!q.empty()) {
            Node* current = q.front();
            q.pop();
            out << current->data << ' ';
            if (current->left != nullptr) q.push(current->left);
            if (current->right != nullptr) q.push(current->right);
        }
        out << '\n';
    }

    int countNodes() const { return countImpl(root_); }
    int height() const { return heightImpl(root_); }

    ~BinaryTree() { destroy(root_); }
};

// Binary Search Tree with CRUD operations, traversals, minimum, maximum, and height
class BinarySearchTree {
    struct Node {
        int data;
        Node* left;
        Node* right;
        explicit Node(int value) : data(value), left(nullptr), right(nullptr) {}
    };
    Node* root_ = nullptr;

    Node* insertImpl(Node* node, int value, bool& inserted) {
        if (node == nullptr) {
            inserted = true;
            return new Node(value);
        }
        if (value < node->data) node->left = insertImpl(node->left, value, inserted);
        else if (value > node->data) node->right = insertImpl(node->right, value, inserted);
        return node;
    }

    bool searchImpl(Node* node, int key) const {
        if (node == nullptr) return false;
        if (node->data == key) return true;
        if (key < node->data) return searchImpl(node->left, key);
        return searchImpl(node->right, key);
    }

    Node* findMinNode(Node* node) const {
        while (node != nullptr && node->left != nullptr) node = node->left;
        return node;
    }

    Node* findMaxNode(Node* node) const {
        while (node != nullptr && node->right != nullptr) node = node->right;
        return node;
    }

    Node* deleteImpl(Node* node, int key) {
        if (node == nullptr) return nullptr;
        if (key < node->data) node->left = deleteImpl(node->left, key);
        else if (key > node->data) node->right = deleteImpl(node->right, key);
        else {
            if (node->left == nullptr) {
                Node* replacement = node->right;
                delete node;
                return replacement;
            }
            if (node->right == nullptr) {
                Node* replacement = node->left;
                delete node;
                return replacement;
            }
            Node* successor = findMinNode(node->right);
            node->data = successor->data;
            node->right = deleteImpl(node->right, successor->data);
        }
        return node;
    }

    void inorderImpl(Node* node, std::ostream& out) const {
        if (node == nullptr) return;
        inorderImpl(node->left, out);
        out << node->data << ' ';
        inorderImpl(node->right, out);
    }

    void preorderImpl(Node* node, std::ostream& out) const {
        if (node == nullptr) return;
        out << node->data << ' ';
        preorderImpl(node->left, out);
        preorderImpl(node->right, out);
    }

    void postorderImpl(Node* node, std::ostream& out) const {
        if (node == nullptr) return;
        postorderImpl(node->left, out);
        postorderImpl(node->right, out);
        out << node->data << ' ';
    }

    int countImpl(Node* node) const {
        if (node == nullptr) return 0;
        return 1 + countImpl(node->left) + countImpl(node->right);
    }

    int heightImpl(Node* node) const {
        if (node == nullptr) return -1;
        return 1 + std::max(heightImpl(node->left), heightImpl(node->right));
    }

    void destroy(Node* node) {
        if (node == nullptr) return;
        destroy(node->left);
        destroy(node->right);
        delete node;
    }

public:
    BinarySearchTree() = default;
    BinarySearchTree(const BinarySearchTree&) = delete;
    BinarySearchTree& operator=(const BinarySearchTree&) = delete;

    bool insert(int value) {
        bool inserted = false;
        root_ = insertImpl(root_, value, inserted);
        return inserted;
    }

    bool search(int key) const { return searchImpl(root_, key); }

    bool remove(int key) {
        if (!search(key)) return false;
        root_ = deleteImpl(root_, key);
        return true;
    }

    bool update(int oldValue, int newValue) {
        if (!search(oldValue)) return false;
        if (oldValue == newValue) return true;
        if (search(newValue)) return false;
        root_ = deleteImpl(root_, oldValue);
        bool inserted = false;
        root_ = insertImpl(root_, newValue, inserted);
        return inserted;
    }

    bool minimum(int& value) const {
        Node* node = findMinNode(root_);
        if (node == nullptr) return false;
        value = node->data;
        return true;
    }

    bool maximum(int& value) const {
        Node* node = findMaxNode(root_);
        if (node == nullptr) return false;
        value = node->data;
        return true;
    }

    void inorder(std::ostream& out = std::cout) const {
        inorderImpl(root_, out);
        out << '\n';
    }

    void preorder(std::ostream& out = std::cout) const {
        preorderImpl(root_, out);
        out << '\n';
    }

    void postorder(std::ostream& out = std::cout) const {
        postorderImpl(root_, out);
        out << '\n';
    }

    void levelOrder(std::ostream& out = std::cout) const {
        if (root_ == nullptr) {
            out << "Tree is empty\n";
            return;
        }
        std::queue<Node*> q;
        q.push(root_);
        while (!q.empty()) {
            Node* current = q.front();
            q.pop();
            out << current->data << ' ';
            if (current->left != nullptr) q.push(current->left);
            if (current->right != nullptr) q.push(current->right);
        }
        out << '\n';
    }

    int countNodes() const { return countImpl(root_); }
    int height() const { return heightImpl(root_); }

    ~BinarySearchTree() { destroy(root_); }
};

}

namespace graphs {

// Graph representation using an adjacency matrix for directed or undirected unweighted graphs
class AdjacencyMatrixGraph {
    std::vector<std::vector<int>> matrix_;
    bool directed_;

public:
    explicit AdjacencyMatrixGraph(int vertices, bool directed = false)
        : matrix_(vertices > 0 ? static_cast<std::size_t>(vertices) : 0,
                  std::vector<int>(vertices > 0 ? static_cast<std::size_t>(vertices) : 0, 0)),
          directed_(directed) {
        if (vertices <= 0) throw std::invalid_argument("Vertex count must be positive");
    }

    int vertexCount() const { return static_cast<int>(matrix_.size()); }

    bool addEdge(int u, int v) {
        if (!validVertex(u) || !validVertex(v)) return false;
        matrix_[u][v] = 1;
        if (!directed_) matrix_[v][u] = 1;
        return true;
    }

    bool removeEdge(int u, int v) {
        if (!validVertex(u) || !validVertex(v)) return false;
        matrix_[u][v] = 0;
        if (!directed_) matrix_[v][u] = 0;
        return true;
    }

    bool hasEdge(int u, int v) const {
        return validVertex(u) && validVertex(v) && matrix_[u][v] != 0;
    }

    void display(std::ostream& out = std::cout) const {
        for (const auto& row : matrix_) {
            for (int value : row) out << value << ' ';
            out << '\n';
        }
    }

private:
    bool validVertex(int vertex) const {
        return vertex >= 0 && vertex < static_cast<int>(matrix_.size());
    }
};

// Graph representation using an adjacency list for directed or undirected graphs
class AdjacencyListGraph {
    std::vector<std::vector<int>> adj_;
    bool directed_;

public:
    explicit AdjacencyListGraph(int vertices, bool directed = false)
        : adj_(vertices > 0 ? static_cast<std::size_t>(vertices) : 0), directed_(directed) {
        if (vertices <= 0) throw std::invalid_argument("Vertex count must be positive");
    }

    int vertexCount() const { return static_cast<int>(adj_.size()); }

    bool addEdge(int u, int v) {
        if (!validVertex(u) || !validVertex(v)) return false;
        adj_[u].push_back(v);
        if (!directed_) adj_[v].push_back(u);
        return true;
    }

    bool removeEdge(int u, int v) {
        if (!validVertex(u) || !validVertex(v)) return false;
        auto eraseOne = [](std::vector<int>& neighbours, int value) {
            auto it = std::find(neighbours.begin(), neighbours.end(), value);
            if (it == neighbours.end()) return false;
            neighbours.erase(it);
            return true;
        };
        const bool removed = eraseOne(adj_[u], v);
        if (!directed_) eraseOne(adj_[v], u);
        return removed;
    }

    const std::vector<int>& neighbours(int vertex) const {
        if (!validVertex(vertex)) throw std::out_of_range("Invalid vertex");
        return adj_[vertex];
    }

    void display(std::ostream& out = std::cout) const {
        for (int i = 0; i < static_cast<int>(adj_.size()); ++i) {
            out << i << " -> ";
            for (int neighbour : adj_[i]) out << neighbour << ' ';
            out << '\n';
        }
    }

    std::vector<int> bfs(int start) const {
        if (!validVertex(start)) throw std::out_of_range("Invalid start vertex");
        std::vector<bool> visited(adj_.size(), false);
        std::vector<int> order;
        std::queue<int> q;
        visited[start] = true;
        q.push(start);
        while (!q.empty()) {
            const int node = q.front();
            q.pop();
            order.push_back(node);
            for (int neighbour : adj_[node]) {
                if (!visited[neighbour]) {
                    visited[neighbour] = true;
                    q.push(neighbour);
                }
            }
        }
        return order;
    }

    std::vector<int> dfsRecursive(int start) const {
        if (!validVertex(start)) throw std::out_of_range("Invalid start vertex");
        std::vector<bool> visited(adj_.size(), false);
        std::vector<int> order;
        dfsRecursiveImpl(start, visited, order);
        return order;
    }

    std::vector<int> dfsIterative(int start) const {
        if (!validVertex(start)) throw std::out_of_range("Invalid start vertex");
        std::vector<bool> visited(adj_.size(), false);
        std::vector<int> order;
        std::stack<int> st;
        st.push(start);
        visited[start] = true;
        while (!st.empty()) {
            const int node = st.top();
            st.pop();
            order.push_back(node);
            for (int i = static_cast<int>(adj_[node].size()) - 1; i >= 0; --i) {
                const int neighbour = adj_[node][i];
                if (!visited[neighbour]) {
                    visited[neighbour] = true;
                    st.push(neighbour);
                }
            }
        }
        return order;
    }

private:
    bool validVertex(int vertex) const {
        return vertex >= 0 && vertex < static_cast<int>(adj_.size());
    }

    void dfsRecursiveImpl(int node, std::vector<bool>& visited,
                          std::vector<int>& order) const {
        visited[node] = true;
        order.push_back(node);
        for (int neighbour : adj_[node]) {
            if (!visited[neighbour]) dfsRecursiveImpl(neighbour, visited, order);
        }
    }
};

// BFS traversal using an adjacency list from a specified starting vertex
inline std::vector<int> BFS(const std::vector<std::vector<int>>& adj, int start) {
    const int vertices = static_cast<int>(adj.size());
    if (start < 0 || start >= vertices) throw std::out_of_range("Invalid start vertex");
    std::vector<bool> visited(vertices, false);
    std::vector<int> order;
    std::queue<int> q;
    visited[start] = true;
    q.push(start);
    while (!q.empty()) {
        const int node = q.front();
        q.pop();
        order.push_back(node);
        for (int neighbour : adj[node]) {
            if (neighbour < 0 || neighbour >= vertices) throw std::out_of_range("Invalid neighbour");
            if (!visited[neighbour]) {
                visited[neighbour] = true;
                q.push(neighbour);
            }
        }
    }
    return order;
}

// Recursive DFS traversal using an adjacency list from a specified starting vertex
inline void DFSRecursiveImpl(int node, const std::vector<std::vector<int>>& adj,
                             std::vector<bool>& visited, std::vector<int>& order) {
    visited[node] = true;
    order.push_back(node);
    for (int neighbour : adj[node]) {
        if (neighbour < 0 || neighbour >= static_cast<int>(adj.size()))
            throw std::out_of_range("Invalid neighbour");
        if (!visited[neighbour]) DFSRecursiveImpl(neighbour, adj, visited, order);
    }
}

inline std::vector<int> DFSRecursive(const std::vector<std::vector<int>>& adj, int start) {
    const int vertices = static_cast<int>(adj.size());
    if (start < 0 || start >= vertices) throw std::out_of_range("Invalid start vertex");
    std::vector<bool> visited(vertices, false);
    std::vector<int> order;
    DFSRecursiveImpl(start, adj, visited, order);
    return order;
}

// Iterative DFS traversal using an explicit stack and adjacency list
inline std::vector<int> DFSIterative(const std::vector<std::vector<int>>& adj, int start) {
    const int vertices = static_cast<int>(adj.size());
    if (start < 0 || start >= vertices) throw std::out_of_range("Invalid start vertex");
    std::vector<bool> visited(vertices, false);
    std::vector<int> order;
    std::stack<int> st;
    st.push(start);
    visited[start] = true;
    while (!st.empty()) {
        const int node = st.top();
        st.pop();
        order.push_back(node);
        for (int i = static_cast<int>(adj[node].size()) - 1; i >= 0; --i) {
            const int neighbour = adj[node][i];
            if (neighbour < 0 || neighbour >= vertices)
                throw std::out_of_range("Invalid neighbour");
            if (!visited[neighbour]) {
                visited[neighbour] = true;
                st.push(neighbour);
            }
        }
    }
    return order;
}

}

}
