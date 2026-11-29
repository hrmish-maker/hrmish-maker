The Winterfell Defenses Game is a Game of Thrones-themed game where the main objective is that Winterfell's 
walls have weakness values and you are trying to find all the walls whose values fall in a certain range
then add them up.

After my first Hulk Smash game, the next project chosen was a Game of Thrones-themed game, so my goal was to create
a Binary Search Tree from wall weakness values, search for wall with very high weakness, and print a defense report.

When creating the Binary Search Tree for this game, one major hurdle I ran into was to keep track of the
weakness values, so I used the sumOfWallWeakness() function to check the Binary Search Tree and check 
if a node is between low and high, and add it to the list of wall values to put in the Binary Search 
Tree.

Program full code below:

package module6;

import module6.BinarySearchTree.*;
import java.util.ArrayList;

public class WinterfellDefensesStarter {
    static int totalSum = 0;
    static ArrayList<Integer> walls = new ArrayList<>();

    public static int sumOfWallWeakness(Node root, int low, int high){

        return totalSum;
    }

    public static void main(String[] args) {
        int[] winterfellWalls = {10, 5, 15, 7, 13, 2, 18, 20,19};

        BinarySearchTree bst = new BinarySearchTree(winterfellWalls);

        Node root = bst.root;
        sumOfWallWeakness(root, 15, 20);

        System.out.println("Winterfell Defense Report:");
        System.out.println("Current Walls that can be examined: ");
        for (int wall : walls) {
            System.out.print(wall + " ");
        }
        System.out.println("\nNumber of Walls in Range: " + walls.size());
        System.out.println("Sum of Vulnerabilities in Range: " + totalSum);
    }
}
