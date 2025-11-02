
<!-- create database sql commend -->
CREATE DATABASE task_manager;


<!-- create user table sql commend -->
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);



<!-- insert user sql commend -->
INSERT INTO users (name, email) VALUES
('Anik', 'anik@example.com'),
('Rafi', 'rafi@example.com'),
('Sara', 'sara@example.com'),
('Joy', 'joy@example.com');


<!-- create tasks table sql commend -->
CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    title VARCHAR(150),
    description TEXT,
    status VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);


<!-- insert tasks sql commend -->
INSERT INTO tasks (user_id, title, description, status) VALUES
(1, 'Design Homepage', 'Create homepage layout', 'Pending'),
(1, 'Fix Navbar', 'Resolve navbar issue', 'Completed'),
(2, 'Setup Database', 'Create DB structure', 'In Progress'),
(2, 'Write API', 'Develop REST API', 'Pending'),
(3, 'Testing', 'Run integration tests', 'Pending'),
(3, 'Deploy App', 'Deploy to production server', 'Pending'),
(4, 'Fix Bugs', 'Resolve reported bugs after testing', 'Completed');



<!-- tasks all SELECT sql commend -->
SELECT * FROM tasks;




<!-- tasks update status sql commend -->
UPDATE tasks SET status = 'In Progress' WHERE id = 1;



<!-- tasks deleted sql commend -->
DELETE FROM tasks WHERE id = 4;


<!-- sorting and limit/pagination -->
SELECT * FROM tasks ORDER BY created_at DESC LIMIT 3;



<!-- Aggregator Functions -->
SELECT users.name, COUNT(tasks.id) AS total_tasks
FROM users
LEFT JOIN tasks ON users.id = tasks.user_id
GROUP BY users.name;


<!-- Inner Join -->
SELECT users.name, tasks.title, tasks.status
FROM users
INNER JOIN tasks ON users.id = tasks.user_id;


<!-- Left Join -->
SELECT users.name, tasks.title
FROM users
LEFT JOIN tasks ON users.id = tasks.user_id;

