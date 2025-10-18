# oddball-code-challenge-repo-1760791950603-doe-frontend-developer

# Coding Challenge

## Problem Description
Hello John, we are excited to present you with this coding challenge for the Frontend Developer position. This challenge is intended to assess your skills at an intermediate level. Your task will involve building a responsive web application using React and TypeScript, showcasing your abilities in modern frontend development.

## Requirements
- Create a simple task management application.
- The application should allow users to add, complete, and delete tasks.
- Use TypeScript for type safety.
- Implement state management using Redux.
- Ensure the application is responsive and styled with CSS/SCSS.
- Write unit tests for your components using Jest.

## Technical Specifications  
- You should use React and Redux for state management.
- The application must be built with TypeScript.
- Ensure that the application is fully responsive on mobile and desktop devices.
- All components should be modular and reusable.

## Starter Files

### File 1: `src/App.tsx`
```typescript
import React from 'react';
import { Provider } from 'react-redux';
import { createStore } from 'redux';
import rootReducer from './reducers';
import TaskList from './components/TaskList';
import './App.scss';

const store = createStore(rootReducer);

const App: React.FC = () => {
  return (
    <Provider store={store}>
      <div className="app">
        <h1>Task Management</h1>
        <TaskList />
      </div>
    </Provider>
  );
};

export default App;
```

### File 2: `src/components/TaskList.tsx`  
```typescript
import React from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { addTask, deleteTask, completeTask } from '../actions/taskActions';
import { Task } from '../types';
import './TaskList.scss';

const TaskList: React.FC = () => {
  const tasks = useSelector((state: any) => state.tasks);
  const dispatch = useDispatch();
  const [taskInput, setTaskInput] = React.useState<string>('');

  const handleAddTask = () => {
    if (taskInput.trim()) {
      dispatch(addTask(taskInput));
      setTaskInput('');
    }
  };

  return (
    <div className="task-list">
      <input 
        type="text" 
        value={taskInput} 
        onChange={(e) => setTaskInput(e.target.value)} 
        placeholder="Add a new task..." 
      />
      <button onClick={handleAddTask}>Add Task</button>
      <ul>
        {tasks.map((task: Task) => (
          <li key={task.id} className={task.completed ? 'completed' : ''}>
            {task.name}
            <button onClick={() => dispatch(completeTask(task.id))}>Complete</button>
            <button onClick={() => dispatch(deleteTask(task.id))}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
};

export default TaskList;
```

### File 3: `src/reducers/taskReducer.ts` 
```typescript
import { Task } from '../types';
import { ADD_TASK, DELETE_TASK, COMPLETE_TASK } from '../actions/actionTypes';

const initialState: Task[] = [];

const taskReducer = (state = initialState, action: any) => {
  switch (action.type) {
    case ADD_TASK:
      return [
        ...state,
        { id: action.id, name: action.name, completed: false }
      ];
    case COMPLETE_TASK:
      return state.map(task =>
        task.id === action.id ? { ...task, completed: !task.completed } : task
      );
    case DELETE_TASK:
      return state.filter(task => task.id !== action.id);
    default:
      return state;
  }
};

export default taskReducer;
```

## Sample Data 
```csv
id,name,completed
1,Task 1,false
2,Task 2,true
3,Task 3,false
```

## Evaluation Criteria
- Correctness: Does the application function as intended?
- Code Quality: Is the code clean, maintainable, and well-organized?
- Responsiveness: Does the application look good on different screen sizes?
- Testing: Are the components adequately tested?

## Submission Instructions
Please submit your completed code as a ZIP file, including all necessary files to run the application. Ensure to include a README file with instructions on how to set up and run your project.