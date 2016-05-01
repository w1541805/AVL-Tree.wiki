`@startuml

title Assignment 4 Classes

  class BinaryTreeNode<T> {
    Stores data of type <T> as well as links to
    its left, right, and parent nodes.
    ==
    -BinaryTreeNode<T> parent
    -BinaryTreeNode<T> left
    -BinaryTreeNode<T> right
    -T data
    +BinaryTreeNode<T> getParent()
    +BinaryTreeNode<T> getLeft()
    +BinaryTreeNode<T> getRight()
    +T getData()
    +void setParent(BinaryTreeNode<T>)
    +void setLeft(BinaryTreeNode<T>)
    +void setRight(BinaryTreeNode<T>)
    +void setData(T)
  }
  
  class AvlBinaryTreeNode<T> {
    extends BinaryTreeNode with height and balance
    to allow for tree balancing.  balance will be
    calculated by the height of node's left and right nodes
    ==
    -int height
    +int getHeight()
    +int getBalance()
    -int setHeight()
  }
  
  class BinaryTreeIterator<T, N> {
    Allows for some process to be run against the nodes of a tree
    in a user chosen sequence.
    Where T is the type of data and N is the type of node
    ==
    -N<T> rootNode
    -void recursiveGetNextPreorder(N<T> current, func userDefinedProcess, direction)
    -void recursiveGetNextInorder(N<T> current, func userDefinedProcess, direction)
    -void recursiveGetNextPostorder(N<T> current, func userDefinedProcess, direction)
    +void iterate(func userDefinedProcess, sequence, direction)
  }
  
  class BinarySearchTree<T, N> {
    Stores data of type T in nodes of type N in a sorted fashion.
    This tree is non-balanced.
    ==
    -N<T> rootNode
    -N<T> recursiveGet(T data, N<T> current)
    -N<T> recursiveInsert(T data, N<T> current)
    -N<T> recursiveRemove(T data, N<T> current)
    -N<T> getImmediatePredecessor(<N<T> current)
    -N<T> getImmediateSuccessor(N<T> current)
    +void insert(T data)
    +void remove(T data)
    +void get(T data)
    +BinaryTreeIterator<T, N> getIterator()
  }
  
  class AvlBinaryTree<T> {
    Extends the functionality of BinarySearchTree to rebalance after
    insertions and deletions, where T is the type of data
    ==
    -AvlBinaryTreeNode<T> rotateRight(AvlBinaryTreeNode<T> node)
    -AvlBinaryTreeNode<T> rotateLeft(AvlBinaryTreeNode<T> node)
    -AvlBinaryTreeNode<T> balance(AvlBinaryTreeNode<T> node)
    -void adjustHeight(AvlBinaryTreeNode<T> node)
  }
  
  class A4BinaryTreeIterator<T, N> {
    Modifies the functionality of BinaryTreeIterator.  Where
    BinaryTreeIterator operates on the data contained in the tree,
    assignment 4 report generation requires access to the node itself.
    This iterator provides access to the node.
    ==
    -string iterationResult
    -bool displayHierarchy
    -void process(T<N> node)
    +void a4iterate(sequence, direction)
    +string getIterationResult()
  }
  
  class A4AvlTreeIterator<T> {
    Modifies the functionality of A4BinaryTreeIterator.  Where
    A4BinaryTreeIterator can generate output necessary for the assignment reports,
    this iterator can include height and balance data, which are specific
    to the AVL tree type.
    ==
    -int rootHeight
    -bool displayStats
    -void process(AvlBinaryTreeNode<T> node)
  }
  
  class A4BinarySearchTree<T, N> {
    Extends BinarySearchTree by including the ability to get
    an A4BinaryTreeIterator
    ==
    +A4BinaryTreeIterator<T, N> geta4Iterator()
  }
  
  class A4AvlTree<T> {
    Extends AvlBinaryTree by including the ability to get
    an A4AvlTreeIterator
    ==
    +A4AvlTreeIterator<T> geta4Iterator()
  }
  
  BinaryTreeNode <|-up- AvlBinaryTreeNode: Inheritance
  BinarySearchTree "1" *-down- "many" BinaryTreeNode: Composition
  AvlBinaryTree "1" <|-down- BinarySearchTree: Inheritance
  AvlBinaryTree "1" *-down- "many" AvlBinaryTreeNode: Composition
  
  BinaryTreeIterator <|-up- A4BinaryTreeIterator: Inheritance
  A4BinaryTreeIterator <|-up- A4AvlTreeIterator: Inheritance
  
  BinarySearchTree <|-up- A4BinarySearchTree: Inheritance
  AvlBinaryTree <|-up- A4AvlTree:Inheritance

@enduml`