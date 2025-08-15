# LinkedList-
void addLast(int val) {
    Node nn = new Node(val);
    if (head == null) {
        head = nn;
    } else {
        Node curr = head;
        while (curr.next != null) {
            curr = curr.next;
        }
        curr.next = nn;
    }
}
void removeLast() {
    if (head == null) {
        System.out.println("removeLast: list is empty");
    } else if (head.next == null) {
        System.out.println("removeLast: removing " + head.data);
        head = null;
    } else {
        Node prev = null;
        Node curr = head;
        while (curr.next != null) {
            prev = curr;
            curr = curr.next;
        }
        System.out.println("removeLast: removing " + curr.data);
        prev.next = null;
    }
}
void removeFirst() {
    if (head == null) {
        System.out.println("removeFirst: list is empty");
    } else {
        System.out.println("removeFirst: removing " + head.data);
        head = head.next;
    }
}
void reverse() {
    Node prev = null;
    Node curr = head;
    while (curr != null) {
        Node next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    head = prev;
    System.out.println("reverse: done");
}
void removeKthFromEnd(int k) {
    if (k <= 0) {
        System.out.println("k must be >= 1");
        return;
    }

    Node dummy = new Node(0);
    dummy.next = head;
    Node fast = dummy;
    Node slow = dummy;

    int steps = 0;
    while (steps < k && fast.next != null) {
        fast = fast.next;
        steps++;
    }
    if (steps < k) {
        System.out.println("k larger than list length");
        return;
    }

    while (fast.next != null) {
        fast = fast.next;
        slow = slow.next;
    }

    Node toDelete = slow.next;
    if (toDelete != null) {
        System.out.println("Removing " + toDelete.data);
        slow.next = toDelete.next;
    }
    head = dummy.next;
}
