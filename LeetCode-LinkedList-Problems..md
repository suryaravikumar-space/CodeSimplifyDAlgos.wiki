# 206. Reverse Linked List

[Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/description/)

`class Solution {
    public ListNode reverseList(ListNode head) {
        Stack<ListNode> stack = new Stack<ListNode>();
        ListNode temp = head;

        if(head == null) return head;
        while(temp!=null){
            stack.push(temp);
            temp = temp.next;
        }

        head = stack.pop();
        
        ListNode stackTemp = head;

        while(stack.size()>0){
            stackTemp.next = stack.pop();
            stackTemp = stackTemp.next;
            if(stack.size()==0)  stackTemp.next = null;


        }

        return head;

    }
}`