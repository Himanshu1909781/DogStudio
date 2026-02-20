# DogStudio

This project is an interactive 3D web experience built using React, Three.js, and React Three Fiber to create a visually engaging and immersive interface. The application renders an animated 3D dog model loaded through GLTF and enhanced with custom materials and shader modifications. GSAP and ScrollTrigger are used to implement smooth, scroll-based animations that dynamically control the model’s position and rotation as users navigate through different sections of the webpage.

A key highlight of this project is the implementation of custom Matcap shader transitions using `onBeforeCompile`. Multiple matcap textures are preloaded, and their blending is controlled through shader uniforms, allowing seamless material transitions triggered by hover interactions on specific UI elements. This creates a dynamic connection between the DOM and the WebGL scene.

The project also demonstrates efficient texture handling, animation control using `useAnimations`, and advanced rendering configurations such as tone mapping and color space management. By combining real-time 3D rendering with responsive UI interactions, this project showcases strong skills in creative development, shader customization, and modern front-end 3D web technologies, making it suitable for high-end portfolios and interactive digital experiences.
