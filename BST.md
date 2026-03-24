1.  1 becomes the root.  
    5 is greater than 1, so it goes to the right.  
    9 is greater than 1 and 5, so it goes to the right of 5.  
    2 is greater than 1 but less than 5, so it goes to the left of 5.  
    4 is greater than 1, less than 5, and greater than 2, so it goes to the right of 2.  
    10 is greater than 1, 5, and 9, so it goes to the right of 9.  
    6 is greater than 1 and 5, but less than 9, so it goes to the left of 9.  
    3 is greater than 1, less than 5, and greater than 2, but less than 4, so it goes to the left of 4.  
    8 is greater than 1, 5, and 6, but less than 9, so it goes to the right of 6.  
2.  2^9 = 512 2^10 = 1,024 Since 1,000 falls between these powers of 9 and 10, the maximum number of steps is 10.
3.  Start at the Root of the tree.  
    If the tree is empty, return null.  
    While the current node has a right child:  
    Move to the right child.  
    Return the value of the current node.  
4.
```  
#include <iostream>
#include <vector>

struct Node {
    int data;
    Node* left;
    Node* right;

    Node(int val) : data(val), left(nullptr), right(nullptr) {}
};

class BST {
public:
    Node* root;

    BST() : root(nullptr) {}

    void insert(int val) {
        root = insertRecursive(root, val);
    }

private:
    Node* insertRecursive(Node* node, int val) {
        if (node == nullptr) {
            return new Node(val);
        }

        if (val < node->data) {
            node->left = insertRecursive(node->left, val);
        } else if (val > node->data) {
            node->right = insertRecursive(node->right, val);
        }
        return node;
    }
};
```