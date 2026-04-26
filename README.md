<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rating & Review System</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f9;
      margin: 0;
      padding: 20px;
      display: flex;
      justify-content: center;
    }
    .container {
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      width: 400px;
    }
    h1 {
      text-align: center;
    }
    .stars {
      display: flex;
      justify-content: center;
      margin: 10px 0;
    }
    .star {
      font-size: 30px;
      cursor: pointer;
      color: #ccc;
    }
    .star.selected {
      color: gold;
    }
    textarea {
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    button {
      width: 100%;
      padding: 10px;
      border: none;
      border-radius: 5px;
      background: #2196F3;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background: #1976D2;
    }
    .reviews {
      margin-top: 20px;
    }
    .review {
      background: #f9f9f9;
      padding: 10px;
      margin-bottom: 10px;
      border-radius: 5px;
    }
    .review strong {
      color: #2196F3;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Rate & Review</h1>
    <div class="stars" id="stars"></div>
    <textarea id="reviewInput" placeholder="Write your review..."></textarea>
    <button onclick="submitReview()">Submit</button>
    <div class="reviews" id="reviews"></div>
  </div>

  <script>
    const starsEl = document.getElementById("stars");
    const reviewsEl = document.getElementById("reviews");
    const reviewInput = document.getElementById("reviewInput");

    let selectedRating = 0;

    // Render stars
    for (let i = 1; i <= 5; i++) {
      const star = document.createElement("span");
      star.textContent = "★";
      star.className = "star";
      star.onclick = () => selectRating(i);
      starsEl.appendChild(star);
    }

    function selectRating(rating) {
      selectedRating = rating;
      document.querySelectorAll(".star").forEach((star, index) => {
        star.classList.toggle("selected", index < rating);
      });
    }

    function submitReview() {
      const reviewText = reviewInput.value.trim();
      if (selectedRating === 0 || !reviewText) {
        alert("Please select a rating and write a review.");
        return;
      }

      const reviewDiv = document.createElement("div");
      reviewDiv.className = "review";
      reviewDiv.innerHTML = `
        <strong>${"★".repeat(selectedRating)}</strong>
        <p>${reviewText}</p>
      `;
      reviewsEl.appendChild(reviewDiv);

      // Reset
      selectedRating = 0;
      reviewInput.value = "";
      document.querySelectorAll(".star").forEach(star => star.classList.remove("selected"));
    }
  </script>
</body>
</html>
