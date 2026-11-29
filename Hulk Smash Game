This game that I made a year ago is called the Hulk Smash Game. As the name suggests, this is an Avengers-themed Java game 
where you, as the Hulk, have to smash as many objects as possible, the more things you smash, the more points you earn.

The idea behind this project came all the way back a year ago as a school project, when my teacher told me to create 
an Avengers-themed game. So, when I started on this project, the goal was to build this game using a Max Heap, which 
always keeps the biggest item on the top, so Hulk can smash the largest object first. The goal is to smash the two
largest objects until one remains. 

At first, the code was not reading the largest object and was going in a random order, sometimes starting from the 
smallest or even the middle. So I implemented a Heapify() function that fixes the heap whenever the order is broken
by swapping the number in the front whenever there is a bigger number after it.

Program full code below:

package module5;
public class HulkSmash {
    public int objectSmash(int[] objects){
        return 0;
    }
    public static void main(String[] args) {
        System.out.println("Here's where you'll have your Hulk smash objects");
    }
}

package module5;
import java.util.List;
public interface HeapInterface {
    List<Integer> getHeap();
    void swap(int index1, int index2);
    void insert(int value);
    // Remove the root of the heap
    Integer remove();
    // heapify method is used to enforce the heap property on a tree where this
    property may currently be violated at the root
    void heapify(int size, int i);
}

package module5;
public class HeapUtils {
    static int leftChild(int index) {
        return 2 * index + 1; //returns the left child of the index provided in
        the argument
    }
    static int rightChild(int index) {
        return 2 * index + 2; //returns the left child of the index provided in the
        argument
    }
    static int parent(int index) {
        return (index - 1) / 2; // returns the parent of the index provided in the
        argument
    }
}

package module5;
import java.util.ArrayList;
import java.util.List;
import java.util.NoSuchElementException;
import static module5.HeapUtils.*;
public class MaxPQ implements HeapInterface {
    private final List<Integer> heap;
    public MaxPQ(){
        this.heap = new ArrayList<>(); // we aren't using List here because the
        List library is an interface while ArrayList is a concrete class
//ArrayList is implemented using List
        anyways and by using List, we get access to the methods provided by List
    }
    // Additional constructor to initialize a heap with an ArrayList
    public MaxPQ(ArrayList<Integer> numbers) {
// We could simply assign this local heap reference to the incoming
        ArrayList
// but that can lead to unintended side effects because both would point to
        the same memory location
        this.heap = new ArrayList<>(numbers); // copies all elements from numbers
        to heap
// heapify process after copying elements
        for (int i = heap.size() / 2 -1 ; i >= 0; i--) {
            heapify(heap.size(), i);
        }
    }
    public List<Integer> getHeap(){
        return new ArrayList<>(heap); // this is our basic constructor function
    }
    public void swap(int index1, int index2){
        int temp = heap.get(index1); //sets a temporary integer in memory of index
        1
        heap.set(index1, heap.get(index2)); //swaps index 1 with index 2
        heap.set(index2, temp); //utilizes the temp value in memory to set index 2
        to the original index 1
    }
    public void insert(int value){
        heap.add(value); //adds the value to the Array List
        int current = heap.size() - 1; // gets the index position of the newly
        inserted method
//loop will run until either the head of the heap is reached or the current
        node is smaller than the parent
        while(current > 0 && heap.get(current) > heap.get(parent(current))){
            swap(current, parent(current)); //swaps the current node with the
            parent node
            current = parent(current); //sets the current node to the parent node.
        }
    }
    // Remove the root of the heap
    public Integer remove() {
        if (heap.isEmpty()) {
            throw new NoSuchElementException("The heap is empty, nothing to
                    remove.");
        }
// Swap the root with the last node
        int lastNode = heap.size() - 1;
        swap(0, lastNode);
// Remove the last node and save it to return later
        int removed = heap.remove(lastNode);
// If any elements are left, restore the heap property
        if (!heap.isEmpty()) {
            heapify(heap.size(), 0);
        }
        return removed;
    }
    // heapify method
// heapify method is used to enforce the heap property on a tree where this
    property may currently be violated at the root
    public void heapify(int size, int i) {
        int largest = i; // Assume the current (root) is largest
        int left = leftChild(i); // find index of left child node
        int right = rightChild(i); // find index of right child node
// If left child is larger than root
        if (left < size && heap.get(left) > heap.get(largest)){
            largest = left; // then point `largest` to left child
        }
// If right child is larger than the largest so far
        if (right < size && heap.get(right) > heap.get(largest)){
            largest = right; // then point `largest` to right child
        }
// If largest is not root (i.e., either left or right child is larger than
        root)
        if (largest != i) {
            swap(i, largest); // swap the root with the larger child
            heapify(size, largest); // recursively heapify the affected subtree
        }
    }
}
