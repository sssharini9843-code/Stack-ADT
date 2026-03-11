class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

# Stack ADT: Last-In-First-Out (LIFO)
class Stack:
    def __init__(self):
        self.top = None

    def push(self, data):
        """Insert at the beginning (O(1))"""
        new_node = Node(data)
        new_node.next = self.top
        self.top = new_node
        print(f"Pushed: {data}")

    def pop(self):
        """Delete from the beginning (O(1))"""
        if self.top is None:
            return "Stack Underflow"
        popped_val = self.top.data
        self.top = self.top.next
        return popped_val

    def display(self):
        """Traverse and display the stack"""
        if not self.top:
            print("Stack is empty.")
            return
        curr = self.top
        print("Stack (Top to Bottom):", end=" ")
        while curr:
            print(curr.data, end=" -> ")
            curr = curr.next
        print("None")


output:
Pushed: 10
Pushed: 20
Pushed: 30
Stack (Top to Bottom): 30 -> 20 -> 10 -> None
Popped: 30
Stack (Top to Bottom): 20 -> 10 -> None
