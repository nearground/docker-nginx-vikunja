<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>
<!--
*** Thanks for checking out the Best-README-Template. If you have a suggestion
*** that would make this better, please fork the repo and create a pull request
*** or simply open an issue with the tag "enhancement".
*** Don't forget to give the project a star!
*** Thanks again! Now go create something AMAZING! :D
-->



<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links
-->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![project_license][license-shield]][license-url]


<!-- PROJECT LOGO -->
<br />



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project
This is the code repo summarizing how to setup Vikunja with Reverse Proxying in SELinux-enabled (aka rootless) Docker! This setup, alongside proper configuration of wireguard, will enable you to host a Vikunja server from your home. For a full walk-through of what I'm doing in each file, check out my blog entry:
<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- GETTING STARTED -->
## Getting Started
Clone the repo, install docker, enable SELinux for docker, run `docker compose up`, or `docker compose -d up` for detached mode.
Replace `centzon.org` in the nginx.conf file with your own domain. Replace with `localhost` if you don't have one.  
The server should be reachable at `http://localhost:3456`
Run `docker compose down` when done.
For SELinux (Arch, Fedora, Redhat): No more setup needed, no need to fiddle with contexts.
Other Linux: You might need to replace the `:z` suffix in each `volumes` entry in the `docker-compose.yml` file with `:ro` or `:rw`, depending on what works. You might also have to delete the `users` directive in the nginx service if not running in rootless mode.

If issues with access denied still persist, you may have to debug by `chmod 777`ing the repo folder.

### Prerequisites

This guide was made after setting a working server in Fedora, so YMMV. Don't be afraid to reach out to me if you have any issues running it. I know it took me a long time to figure it all out.

<!-- LICENSE -->
## License

Distributed under the Creative Commons License.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTACT -->
## Contact

Martin Munguia - [martinmunguia.com](https://martinmunguia.com) - me@martinmunguia.com

Project Link: [https://github.com/nearground/docker_nginx_vikunja](https://github.com/nearground/docker_nginx_vikunja)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* []()
* []()
* []()

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[contributors-shield]: https://img.shields.io/github/contributors/nearground/docker_nginx_vikunja.svg?style=for-the-badge
[contributors-url]: https://github.com/nearground/docker_nginx_vikunja/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/nearground/docker_nginx_vikunja.svg?style=for-the-badge
[forks-url]: https://github.com/nearground/docker_nginx_vikunja/network/members
[stars-shield]: https://img.shields.io/github/stars/nearground/docker_nginx_vikunja.svg?style=for-the-badge
[stars-url]: https://github.com/nearground/docker_nginx_vikunja/stargazers
[issues-shield]: https://img.shields.io/github/issues/nearground/docker_nginx_vikunja.svg?style=for-the-badge
[issues-url]: https://github.com/nearground/docker_nginx_vikunja/issues
[license-shield]: https://img.shields.io/github/license/nearground/docker_nginx_vikunja.svg?style=for-the-badge
[license-url]: https://github.com/nearground/docker_nginx_vikunja/blob/master/LICENSE.txt
[product-screenshot]: images/screenshot.png
<!-- Shields.io badges. You can a comprehensive list with many more badges at: https://github.com/inttter/md-badges -->
[Next.js]: https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white
[Next-url]: https://nextjs.org/
[React.js]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://reactjs.org/
[Vue.js]: https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D
[Vue-url]: https://vuejs.org/
[Angular.io]: https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white
[Angular-url]: https://angular.io/
[Svelte.dev]: https://img.shields.io/badge/Svelte-4A4A55?style=for-the-badge&logo=svelte&logoColor=FF3E00
[Svelte-url]: https://svelte.dev/
[Laravel.com]: https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white
[Laravel-url]: https://laravel.com
[Bootstrap.com]: https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white
[Bootstrap-url]: https://getbootstrap.com
[JQuery.com]: https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white
[JQuery-url]: https://jquery.com 
