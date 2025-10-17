# Captcha Solver Interface

This project provides a simple, responsive web interface for displaying and submitting solutions for CAPTCHA images. It's designed to be a client-side component, allowing users to view a CAPTCHA and input their answer.

## Features

*   **Dynamic Image Loading**: Load CAPTCHA images from a specified URL parameter or use a default image.
*   **User Input Field**: A dedicated input field for users to type their CAPTCHA solution.
*   **Responsive Design**: Built with Tailwind CSS, ensuring a clean and adaptable layout across various devices.
*   **Client-Side Feedback**: Provides immediate feedback on the user's input (demonstrative, not actual verification).

## Technologies Used

*   **HTML5**: For the basic structure of the web page.
*   **Tailwind CSS**: For utility-first styling and responsive design.
*   **JavaScript**: For dynamic content loading and user interaction.

## Usage

To use this CAPTCHA solver interface:

1.  **Open `index.html`**: Simply open the `index.html` file in your web browser.
2.  **Default Image**: By default, the interface will display `sample.png` as the CAPTCHA image.
    *   *Note*: The `sample.png` image displays the text "ADURS" in a stylized, green font on a black background.
3.  **Specify Custom Image URL**: You can provide a custom CAPTCHA image by appending a `url` query parameter to the URL in your browser's address bar.

    **Example:**
    `file:///path/to/your/project/index.html?url=https://example.com/some-captcha-image.png`
    or if hosted on a server:
    `https://yourdomain.com/index.html?url=https://example.com/some-captcha-image.png`

4.  **Enter Solution**: Type the text you see in the CAPTCHA image into the provided input field.
5.  **Submit**: Click the "Submit Captcha" button or press `Enter` to see the entered text. In a real-world scenario, this input would be sent to a server for verification.

## Local Development

No special setup is required for local development beyond a web browser. Just open `index.html`.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.
