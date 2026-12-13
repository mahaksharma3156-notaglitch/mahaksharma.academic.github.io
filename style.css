
:root {
    --ink: #172536;
    --ink-soft: #405064;
    --blue: #355d82;
    --paper: #f8f8f6;
    --white: #ffffff;
    --line: #d9dee3;
    --muted: #596b7d;

    --sans: "DM Sans", Arial, sans-serif;
    --serif: "Libre Baskerville", Georgia, serif;
}


/* RESET */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 90px;
}

body {
    background: var(--paper);
    color: var(--ink);
    font-family: var(--sans);
    line-height: 1.6;
    overflow-wrap: break-word;
}

a {
    color: inherit;
    text-decoration: none;
}

a:focus-visible,
button:focus-visible {
    outline: 2px solid #527fa7;
    outline-offset: 5px;
}

.skip-link {
    position: fixed;
    top: 8px;
    left: 12px;
    z-index: 100;
    background: var(--ink);
    color: white;
    padding: 12px 18px;
    transform: translateY(-150%);
}

.skip-link:focus {
    transform: translateY(0);
}


/* CONTAINER */

.wide-container {
    width: min(1160px, calc(100% - 56px));
    margin: 0 auto;
}


/* HEADER */

.site-header {
    position: sticky;
    top: 0;
    z-index: 20;

    background: rgba(248, 248, 246, .95);
    backdrop-filter: blur(12px);

    border-bottom: 1px solid var(--line);
}

.header-inner {
    width: min(1160px, calc(100% - 56px));
    min-height: 72px;

    margin: auto;

    display: flex;
    align-items: center;
    justify-content: space-between;
}

.brand {
    display: flex;
    align-items: center;
    gap: 10px;

    color: var(--ink);

    font-size: .9rem;
    font-weight: 700;
}

.brand-mark {
    width: 34px;
    height: 34px;

    display: flex;
    align-items: center;
    justify-content: center;

    border: 1px solid var(--ink);

    font-family: var(--serif);
    font-size: .65rem;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: clamp(13px, 2vw, 28px);
}

.nav-links a {
    color: var(--muted);

    font-size: .85rem;
    font-weight: 600;

    padding: 9px 0;

    border-bottom: 2px solid transparent;

    transition: color .2s ease,
                border-color .2s ease;
}

.nav-links a:hover,
.nav-links a.active {
    color: var(--ink);
}

.nav-links a.active {
    border-color: var(--blue);
}

.menu-toggle {
    display: none;

    min-width: 44px;
    min-height: 44px;

    border: 0;
    background: transparent;

    color: var(--ink);

    font-size: 1.4rem;
    cursor: pointer;
}


/* SECTION LABELS */

.section-label {
    color: var(--blue);

    font-size: .71rem;
    font-weight: 700;

    letter-spacing: .15em;
}


/* HERO */

.hero {
    width: min(1160px, calc(100% - 56px));
    min-height: 620px;

    margin: auto;

    display: grid;
    grid-template-columns: 1.25fr .75fr;

    align-items: center;

    gap: 100px;
}

.hero-left {
    padding-top: 10px;
}

.hero h1 {
    margin-top: 20px;

    color: var(--ink);

    font-family: var(--serif);

    font-size: clamp(3.4rem, 6vw, 5.5rem);
    font-weight: 400;

    line-height: .98;

    letter-spacing: -.045em;
}

.hero h1 em {
    color: var(--blue);
    font-weight: 400;
}

.location-line {
    margin-top: 20px;

    color: var(--muted);

    font-size: .77rem;
    font-weight: 600;

    letter-spacing: .08em;
    text-transform: uppercase;
}

.hero-rule {
    width: 60px;
    height: 1px;

    margin: 27px 0 21px;

    background: var(--ink);
}

.hero-intro {
    max-width: 520px;

    color: var(--ink-soft);

    font-size: 1.05rem;
    line-height: 1.8;
}

.hero-actions {
    margin-top: 28px;

    display: flex;
    align-items: center;
    flex-wrap: wrap;

    gap: 27px;
}

.text-link {
    color: var(--ink);

    font-size: .86rem;
    font-weight: 700;
}

.text-link span {
    margin-left: 5px;
    color: var(--blue);
}

.secondary-link {
    color: var(--blue);

    font-size: .86rem;
    font-weight: 700;

    padding-bottom: 2px;

    border-bottom: 1px solid currentColor;
}

.hero-right {
    align-self: center;
    justify-self: end;

    width: 100%;
    max-width: 340px;
}

.image-number {
    margin-bottom: 11px;

    display: flex;
    justify-content: space-between;

    color: var(--muted);

    font-size: .71rem;
    font-weight: 700;

    letter-spacing: .13em;
}

.profile-frame {
    width: 100%;

    aspect-ratio: 4 / 5;

    overflow: hidden;

    border: 1px solid var(--line);
}

.profile-frame img {
    display: block;

    width: 100%;
    height: 100%;

    object-fit: cover;
    object-position: center 70%;
}

.image-caption {
    max-width: 310px;

    margin: 14px 0 0 auto;

    color: var(--muted);

    font-size: .78rem;
    line-height: 1.7;
}


/* SECTION TOPLINE */

.section-topline {
    display: flex;
    justify-content: space-between;

    padding-bottom: 12px;

    border-bottom: 1px solid var(--line);

    color: var(--muted);

    font-size: .71rem;
    font-weight: 700;

    letter-spacing: .15em;
}

.dark-line {
    border-color: #405164;
    color: #aab6c2;
}


/* MAIN HEADINGS */

.research-heading h2,
.publication-heading h2,
.experience-heading h2,
.about-title h2,
.recognition-header h2 {
    color: var(--ink);

    font-family: var(--serif);

    font-size: clamp(1.8rem, 3vw, 2.65rem);

    font-weight: 400;

    line-height: 1.2;

    letter-spacing: -.025em;
}

.research-heading h2 em,
.publication-heading h2 em,
.experience-heading h2 em,
.about-title h2 em,
.recognition-header h2 em {
    color: var(--blue);

    font-weight: 400;
}


/* RESEARCH */

.research-section {
    padding: 80px 0 90px;

    background: var(--white);
}

.research-heading {
    margin: 42px 0 45px;

    display: grid;
    grid-template-columns: 1fr 350px;

    gap: 80px;
    align-items: end;
}

.research-heading > p {
    color: var(--muted);

    font-size: .94rem;
    line-height: 1.8;
}

.research-list {
    border-top: 1px solid var(--line);
}

.research-row {
    min-height: 108px;

    display: grid;
    grid-template-columns: 65px 1fr 390px;

    gap: 28px;
    align-items: center;

    padding: 18px 0;

    border-bottom: 1px solid var(--line);

    transition: padding .2s ease;
}

.research-row:hover {
    padding-left: 10px;
}

.research-number {
    color: var(--muted);

    font-size: .75rem;
    font-weight: 700;
}

.research-title {
    color: var(--ink);

    font-family: var(--serif);

    font-size: 1.12rem;
}

.research-description {
    color: var(--muted);

    font-size: .94rem;
    line-height: 1.7;
}

.research-interest-box {
    margin-top: 43px;
    padding: 21px 0;

    display: grid;
    grid-template-columns: 190px 1fr;

    gap: 40px;

    border-top: 2px solid var(--ink);
    border-bottom: 1px solid var(--line);
}

.interest-label {
    color: var(--blue);

    font-size: .71rem;
    font-weight: 700;

    letter-spacing: .13em;
}

.interest-text {
    color: var(--ink-soft);

    font-size: .94rem;
    line-height: 1.8;
}

.interest-text span {
    color: var(--blue);
    padding: 0 5px;
}


/* PUBLICATIONS */

.publications-section {
    padding: 80px 0 90px;

    background: var(--ink);
}

.publication-heading {
    margin: 42px 0;
}

.publications-section .publication-heading h2 {
    color: white;
}

.publications-section .publication-heading h2 em {
    color: #a9c2d9;
}

.publication-list {
    border-top: 1px solid #405164;
}

.publication-row {
    min-height: 145px;

    display: grid;
    grid-template-columns: 135px minmax(0, 1fr) 35px;

    gap: 30px;
    align-items: center;

    padding: 28px 0;

    border-bottom: 1px solid #405164;
}

.publication-meta {
    align-self: start;

    display: flex;
    flex-direction: column;

    gap: 6px;
}

.publication-meta span {
    color: #dce3ea;

    font-family: var(--serif);

    font-size: .95rem;
}

.publication-meta small {
    color: #b4c5d5;

    font-size: .7rem;
    font-weight: 700;

    letter-spacing: .1em;
}

.publication-main h3 {
    max-width: 790px;

    color: white;

    font-family: var(--serif);

    font-size: 1.08rem;
    font-weight: 400;

    line-height: 1.6;
}

.publication-main p {
    margin-top: 8px;

    color: #b4c5d5;

    font-size: .83rem;
}

.publication-main .publication-description {
    max-width: 720px;

    margin-top: 12px;

    color: #d2dce6;

    font-size: .9rem;
    line-height: 1.7;
}

.publication-index {
    color: #aab6c2;

    font-size: .7rem;
    font-weight: 700;
}


/* EXPERIENCE */

.experience-section {
    padding: 80px 0 95px;

    background: var(--paper);
}

.experience-heading {
    margin-top: 55px;
    margin-bottom: 28px;
}

.research-heading-small h2,
.work-heading h2 {
    margin-top: 11px;
}


/* RESEARCH EXPERIENCE */

.research-experience-list {
    border-top: 1px solid var(--line);
}

.research-experience-row {
    min-height: 112px;

    display: grid;
    grid-template-columns: 110px 52px minmax(0, 1fr);

    gap: 23px;
    align-items: start;

    padding: 25px 0;

    border-bottom: 1px solid var(--line);
}

.experience-year {
    color: var(--muted);

    font-size: .78rem;
    font-weight: 600;

    padding-top: 8px;
}

.experience-marker {
    width: 44px;
    height: 44px;

    display: flex;
    align-items: center;
    justify-content: center;

    background: var(--ink);

    color: white;

    font-family: var(--serif);
    font-size: .9rem;
}

.experience-content h3 {
    color: var(--ink);

    font-family: var(--serif);

    font-size: 1.08rem;
    font-weight: 400;
}

.experience-area {
    margin-top: 5px;

    color: var(--blue);

    font-size: .86rem;
    font-weight: 600;
}

.experience-org {
    margin-top: 3px;

    color: var(--muted);

    font-size: .82rem;
}

.experience-description {
    max-width: 740px;

    margin-top: 9px;

    color: var(--ink-soft);

    font-size: .87rem;
    font-weight: 400;

    line-height: 1.8;
}


/* TRANSITION */

.research-practice {
    margin: 53px 0 20px;
}

.transition-line {
    height: 1px;

    background: var(--line);
}

.transition-content {
    min-height: 95px;

    display: flex;
    align-items: center;

    gap: 20px;
}

.transition-arrow {
    color: var(--blue);

    font-size: 1.7rem;
    font-weight: 300;
}

.transition-content .section-label {
    margin-bottom: 4px;
}

.transition-content p:last-child {
    color: var(--muted);

    font-size: .86rem;
}


/* PROFESSIONAL EXPERIENCE */

.work-heading {
    margin-top: 50px;
}

.work-list {
    margin-top: 29px;

    border-top: 1px solid var(--line);
}

.work-row {
    min-height: 105px;

    display: grid;

    grid-template-columns: 62px minmax(0, 1fr) 155px;

    gap: 23px;
    align-items: start;

    padding: 25px 0;

    border-bottom: 1px solid var(--line);
}

.work-logo {
    width: 52px;
    height: 52px;

    display: flex;
    align-items: center;
    justify-content: center;

    position: relative;
    overflow: hidden;

    border: 1px solid var(--line);

    background: white;
}

.work-logo img {
    position: absolute;
    inset: 6px;

    width: 38px;
    height: 38px;

    margin: auto;

    object-fit: contain;

    visibility: hidden;
}

.work-logo img[src="limetaya.png"] {
    width: 36px;
    height: 36px;
}

.work-logo img[src="amazon.png"] {
    width: 40px;
    height: auto;
}

.work-logo img[src="community-dreams.png"] {
    width: 38px;
    height: 38px;
}

.work-logo img[src="tcs.png"] {
    width: 40px;
    height: 40px;
}

.work-logo img[src="deloitte.png"] {
    width: 40px;
    height: auto;
}

.logo-fallback {
    color: var(--blue);

    font-size: .7rem;
    font-weight: 700;
}

.work-logo.logo-loaded img {
    visibility: visible;
}

.work-logo.logo-loaded .logo-fallback {
    visibility: hidden;
}

.work-position h3 {
    color: var(--ink);

    font-family: var(--serif);

    font-size: 1.08rem;
    font-weight: 400;
}

.work-position p {
    margin-top: 4px;

    color: var(--blue);

    font-size: .86rem;
    font-weight: 600;
}

.work-position .work-description {
    max-width: 740px;

    margin-top: 9px;

    color: var(--ink-soft);

    font-size: .87rem;
    font-weight: 400;

    line-height: 1.8;
}

.work-date {
    color: var(--muted);

    font-size: .78rem;

    padding-top: 5px;

    text-align: right;
}


/* ABOUT */

.about-section {
    padding: 80px 0 90px;

    background: var(--white);
}

.about-layout {
    margin: 47px 0 67px;

    display: grid;

    grid-template-columns: 1fr 1fr;

    gap: 100px;
}

.about-text {
    max-width: 550px;
}

.about-text p {
    margin-bottom: 18px;

    color: var(--ink-soft);

    font-size: .94rem;
    line-height: 1.9;
}


/* EDUCATION */

.education-block {
    border-top: 1px solid var(--line);
}

.education-label {
    padding: 19px 0;

    color: var(--blue);

    font-size: .71rem;
    font-weight: 700;

    letter-spacing: .14em;
}

.education-row {
    min-height: 95px;

    display: grid;
    grid-template-columns: 155px 1fr;

    gap: 28px;
    align-items: center;

    border-top: 1px solid var(--line);
}

.education-date {
    color: var(--muted);

    font-size: .78rem;
    font-weight: 600;
}

.education-row h3 {
    color: var(--ink);

    font-family: var(--serif);

    font-size: 1.08rem;
    font-weight: 400;
}

.education-row p {
    margin-top: 5px;

    color: var(--blue);

    font-size: .86rem;
}


/* RESEARCH AND TECHNICAL SKILLS */

.skills-block {
    margin-top: 34px;

    border-top: 1px solid var(--line);
}

.skills-grid {
    display: grid;

    grid-template-columns: repeat(2, minmax(0, 1fr));

    gap: 1px;

    background: var(--line);
    border: 1px solid var(--line);
}

.skills-grid article {
    padding: 25px;

    background: var(--white);
}

.skills-grid h3 {
    color: var(--ink);

    font-family: var(--serif);

    font-size: 1rem;
    font-weight: 400;
}

.skills-grid p {
    margin-top: 10px;

    color: var(--ink-soft);

    font-size: .87rem;
    line-height: 1.8;
}


/* RECOGNITION */

.recognition-section {
    padding: 80px 0 90px;

    background: var(--paper);
}

.recognition-header {
    margin: 43px 0;
}

.milestone-grid {
    display: grid;

    grid-template-columns: repeat(4, 1fr);

    border-top: 1px solid var(--line);
    border-left: 1px solid var(--line);
}

.milestone {
    min-height: 190px;

    padding: 24px;

    border-right: 1px solid var(--line);
    border-bottom: 1px solid var(--line);

    transition: background .2s ease;
}

.milestone:hover {
    background: var(--white);
}

.milestone > span {
    color: var(--muted);

    font-size: .68rem;
    font-weight: 700;
}

.milestone h3 {
    margin-top: 27px;

    color: var(--ink);

    font-family: var(--serif);

    font-size: .98rem;
    font-weight: 400;

    line-height: 1.5;
}

.milestone p {
    margin-top: 9px;

    color: var(--muted);

    font-size: .8rem;
    line-height: 1.7;
}


/* CONTACT */

.contact-section {
    padding: 90px 0;

    background: var(--ink);
}

.contact-grid {
    display: grid;

    grid-template-columns: 1fr 1fr;

    gap: 100px;
    align-items: end;
}

.contact-grid .section-label {
    color: #a9c2d9;
}

.contact-grid h2 {
    margin-top: 16px;

    color: white;

    font-family: var(--serif);

    font-size: clamp(2.2rem, 4vw, 3.5rem);
    font-weight: 400;

    line-height: 1.12;

    letter-spacing: -.03em;
}

.contact-grid h2 em {
    color: #9fb7cc;
}

.contact-details {
    max-width: 430px;

    padding-bottom: 7px;
}

.contact-details p {
    color: #aab8c5;

    font-size: .98rem;
    line-height: 1.8;
}

.contact-details a {
    display: flex;
    align-items: center;

    width: fit-content;
    max-width: 100%;

    gap: 12px;

    margin-top: 20px;
    padding-bottom: 5px;

    color: white;

    border-bottom: 1px solid #718397;

    font-size: .88rem;
    font-weight: 600;

    overflow-wrap: anywhere;
}

.contact-details a span {
    color: #9fb7cc;
}

.contact-details a:hover {
    color: #a9c2d9;
}


/* FOOTER */

.footer {
    padding: 23px 0;

    background: var(--ink);

    border-top: 1px solid #405164;
}

.footer .wide-container {
    display: flex;
    justify-content: space-between;

    color: #aab8c5;

    font-size: .72rem;
    font-weight: 600;

    letter-spacing: .08em;
}


/* TABLET */

@media (max-width: 1000px) {

    .hero {
        gap: 45px;
    }

    .nav-links {
        gap: 12px;
    }

    .research-row {
        grid-template-columns: 45px 1fr 320px;
        gap: 20px;
    }

    .about-layout {
        gap: 50px;
    }

}


/* MOBILE */

@media (max-width: 800px) {

    .wide-container,
    .header-inner,
    .hero {
        width: min(calc(100% - 36px), 600px);
    }

    .nav-links {
        position: absolute;

        top: 72px;
        left: 18px;
        right: 18px;

        display: none;

        flex-direction: column;
        align-items: stretch;

        padding: 20px;

        background: white;

        border: 1px solid var(--line);

        gap: 10px;

        box-shadow: 0 8px 25px rgba(23, 37, 54, .08);
    }

    .nav-links.open {
        display: flex;

        max-height: calc(100dvh - 90px);
        overflow-y: auto;
    }

    .nav-links a {
        font-size: .95rem;
    }

    .menu-toggle {
        display: block;
    }

    .hero {
        min-height: auto;

        padding: 65px 0;

        grid-template-columns: 1fr;

        gap: 50px;
    }

    .hero h1 {
        font-size: clamp(3.3rem, 14vw, 5rem);
    }

    .hero-right {
        width: 100%;
        max-width: 340px;

        justify-self: start;
    }

    .profile-frame {
        width: 100%;
    }

    .image-caption {
        margin-left: 0;
    }

    .research-heading {
        grid-template-columns: 1fr;

        gap: 22px;
    }

    .research-row {
        grid-template-columns: 42px minmax(0, 1fr);

        gap: 14px;

        padding: 22px 0;
    }

    .research-row:hover {
        padding-left: 0;
    }

    .research-description {
        grid-column: 2;
    }

    .research-interest-box {
        grid-template-columns: 1fr;

        gap: 11px;
    }

    .publication-row {
        grid-template-columns: 90px minmax(0, 1fr);

        gap: 17px;

        padding: 23px 0;
    }

    .publication-index {
        display: none;
    }

    .research-experience-row {
        grid-template-columns: 85px 46px minmax(0, 1fr);

        gap: 14px;
    }

    .work-row {
        grid-template-columns: 53px minmax(0, 1fr);

        gap: 14px;

        padding: 20px 0;
    }

    .work-date {
        grid-column: 2;

        text-align: left;

        padding-top: 0;
    }

    .about-layout,
    .contact-grid {
        grid-template-columns: 1fr;

        gap: 30px;
    }

    .education-row {
        grid-template-columns: 130px 1fr;
    }

    .milestone-grid {
        grid-template-columns: 1fr 1fr;
    }

}


/* SMALL MOBILE */

@media (max-width: 520px) {

    .wide-container,
    .header-inner,
    .hero {
        width: calc(100% - 30px);
    }

    .hero {
        padding: 55px 0;
    }

    .hero-actions {
        gap: 20px;
    }

    .hero-intro {
        font-size: .98rem;
    }

    .research-section,
    .publications-section,
    .experience-section,
    .about-section,
    .recognition-section {
        padding-top: 65px;
        padding-bottom: 70px;
    }

    .publication-row {
        grid-template-columns: 1fr;

        gap: 10px;
    }

    .publication-meta {
        flex-direction: row;
        align-items: baseline;

        gap: 12px;
    }

    .research-experience-row {
        grid-template-columns: 46px minmax(0, 1fr);

        gap: 14px;

        padding: 20px 0;
    }

    .experience-year {
        grid-column: 1 / -1;

        padding-top: 0;
    }

    .skills-grid,
    .milestone-grid {
        grid-template-columns: 1fr;
    }

    .education-row {
        grid-template-columns: 1fr;

        gap: 5px;

        padding: 19px 0;
    }

    .footer .wide-container {
        flex-direction: column;

        gap: 7px;
    }

}


/* REDUCED MOTION ACCESSIBILITY */

@media (prefers-reduced-motion: reduce) {

    html {
        scroll-behavior: auto;
    }

    *,
    *::before,
    *::after {
        transition: none !important;
    }

}
