# Recyclable and Low Fat Products

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Easy |
| **Language** | mysql |
| **Solved On** | December 30, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/recyclable-and-low-fat-products/) |
| **Runtime** | 489 ms |
| **Memory** | 0B |

## Problem Description

<p>Table: <code>Products</code></p>

<pre>+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| product_id  | int     |
| low_fats    | enum    |
| recyclable  | enum    |
+-------------+---------+
product_id is the primary key (column with unique values) for this table.
low_fats is an ENUM (category) of type ('Y', 'N') where 'Y' means this product is low fat and 'N' means it is not.
recyclable is an ENUM (category) of types ('Y', 'N') where 'Y' means this product is recyclable and 'N' means it is not.</pre>

<p>&nbsp;</p>

<p>Write a solution to find the ids of products that are both low fat and recyclable.</p>

<p>Return the result table in <strong>any order</strong>.</p>

<p>The result format is in the following example.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> 
Products table:
+-------------+----------+------------+
| product_id  | low_fats | recyclable |
+-------------+----------+------------+
| 0           | Y        | N          |
| 1           | Y        | Y          |
| 2           | N        | Y          |
| 3           | Y        | Y          |
| 4           | N        | N          |
+-------------+----------+------------+
<strong>Output:</strong> 
+-------------+
| product_id  |
+-------------+
| 1           |
| 3           |
+-------------+
<strong>Explanation:</strong> Only products 1 and 3 are both low fat and recyclable.
</pre>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: CLEAN & EASY || SQL
**Author**: [@bhuvisha0208](https://leetcode.com/bhuvisha0208/)
**Upvotes**: 83 👍
**Link**: [View Original Post](https://leetcode.com/problems/recyclable-and-low-fat-products/solutions/1800607/)

---

	SELECT 
		product_id
	FROM 
		Products
	WHERE 
		low_fats = \'Y\' AND recyclable = \'Y\'

pls upvote if it was helpful :)

</details>
