# Task-6-Enrollment-Form-that-Updates-the-Enrolled-Course-List-in-Real-Time-Using-React.-
import React, { useState } from "react";
import "./App.css";

function App() {
  const courses = [
    "React JS",
    "JavaScript",
    "Python",
    "Java",
    "HTML & CSS",
    "Node.js",
    "MongoDB",
    "Data Science"
  ];

  const [studentName, setStudentName] = useState("");
  const [selectedCourse, setSelectedCourse] = useState("");
  const [enrolledCourses, setEnrolledCourses] = useState([]);
  const [message, setMessage] = useState("");

  const handleEnroll = (e) => {
    e.preventDefault();

    if (!studentName.trim() || !selectedCourse) {
      setMessage("Please fill all the fields!");
      return;
    }

    const alreadyEnrolled = enrolledCourses.some(
      (course) =>
        course.name.toLowerCase() === selectedCourse.toLowerCase()
    );

    if (alreadyEnrolled) {
      setMessage("You are already enrolled in this course!");
      return;
    }

    const newCourse = {
      id: Date.now(),
      name: selectedCourse,
      student: studentName.trim()
    };

    setEnrolledCourses((prev) => [...prev, newCourse]);

    setMessage("Course enrolled successfully!");

    setSelectedCourse("");
  };

  const handleRemove = (id) => {
    setEnrolledCourses((prev) =>
      prev.filter((course) => course.id !== id)
    );

    setMessage("Course removed successfully!");
  };

  return (
    <div className="enrollment-container">

      <div className="enrollment-box">

        <h1>Course Enrollment System</h1>

        <p className="subtitle">
          Enroll in your favourite courses
        </p>

        <form onSubmit={handleEnroll}>

          <label>Student Name</label>

          <input
            type="text"
            placeholder="Enter your name"
            value={studentName}
            onChange={(e) => setStudentName(e.target.value)}
            required
          />

          <label>Select Course</label>

          <select
            value={selectedCourse}
            onChange={(e) => setSelectedCourse(e.target.value)}
            required
          >
            <option value="">Choose a Course</option>

            {courses.map((course, index) => (
              <option value={course} key={index}>
                {course}
              </option>
            ))}
          </select>

          <button type="submit">
            Enroll Now
          </button>

        </form>

        {message && (
          <p className="message">
            {message}
          </p>
        )}

        <div className="course-list">

          <h2>Enrolled Course List</h2>

          <h3>
            Total Enrolled Courses: {enrolledCourses.length}
          </h3>

          {enrolledCourses.length === 0 ? (
            <p className="empty">
              No courses enrolled yet.
            </p>
          ) : (
            enrolledCourses.map((course, index) => (
              <div className="course-card" key={course.id}>

                <div>
                  <h3>{index + 1}. {course.name}</h3>
                  <p>Student: {course.student}</p>
                </div>

                <button
                  className="remove-btn"
                  onClick={() => handleRemove(course.id)}
                  type="button"
                >
                  Remove
                </button>

              </div>
            ))
          )}

        </div>

      </div>

    </div>
  );
}

export default App;
