<script setup>
import { router, usePage } from '@inertiajs/vue3';
import { ref, watch, onBeforeUnmount } from 'vue';

const page = usePage();

const toast = ref(null);
let toastTimer = null;

watch(
    () => page.props.flash?.success,
    (message) => {
        if (!message) return;

        clearTimeout(toastTimer);

        toast.value = message;

        toastTimer = setTimeout(() => {
            toast.value = null;
        }, 5000);
    },
    { immediate: true }
);

onBeforeUnmount(() => {
    clearTimeout(toastTimer);
});

function resendVerification() {
    router.post('/email/verification-notification');
}

function logout() {
    router.post('/logout');
}
</script>

<template>
    <main class="verification-page">
        <Transition name="toast">
            <div v-if="toast" class="toast-notification">
            <i class="fa-solid fa-circle-check"></i>
            <span>{{ toast }}</span>
            </div>
        </Transition>

        <!-- Branding section -->
        <section class="verification-brand">
            <div class="brand-content">
                <span class="brand-label">THE SKATING AWARDS</span>

                <h1>One more step before the spotlight.</h1>

                <p>
                    You're almost there! Verify your email address
                    to complete your registration and join the
                    skating community.
                </p>

                <img
                    src="/public/Images/logo7.png" 
                    alt="Skate Awards"
                />
            </div>
        </section>

        <!-- Verification section -->
        <section class="verification-section">
            <div class="verification-card">

                <div class="mobile-brand">
                    <img src="/public/Images/logo7.png"  alt="Skate Awards" />
                    <span>SKATING AWARDS</span>
                </div>

                <div class="email-icon">
                    <i class="fa-regular fa-envelope"></i>
                </div>

                <h2>Verify your email</h2>

                <p class="subtitle">
                    Thanks for registering with Skate Awards!
                    Before getting started, please verify your
                    email address by clicking the link we just
                    sent you.
                </p>

                <p class="instruction">
                    Didn't receive the email? You can request
                    another verification link below.
                </p>

                <p
                    v-if="page.props.flash?.status === 'verification-link-sent'"
                    class="success-message"
                >
                    <i class="fa-solid fa-circle-check"></i>
                    A new verification link has been sent to your email.
                </p>

                <button
                    @click="resendVerification"
                    class="submit-button"
                >
                    Resend Verification Email
                </button>

                <button
                    @click="logout"
                    class="logout-button"
                >
                    Log Out
                </button>

                <p class="footer-text">
                    Having trouble? Check your spam folder.
                </p>

            </div>
        </section>

    </main>
</template>

<style scoped>
.toast-notification {
    position: fixed;
    top: 25px;
    right: 25px;
    z-index: 9999;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 15px 20px;
    max-width: 350px;
    border-radius: 8px;
    background: #e7f6ec;
    color: #24743d;
    border: 1px solid #b7e4c7;
    box-shadow: 0 4px 15px rgba(0,0,0,.12);
}
.toast-enter-active,
.toast-leave-active {
    transition: all .3s ease;
}
.toast-enter-from,
.toast-leave-to {
    opacity: 0;
    transform: translateY(-15px);
}
.verification-page {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    background: #fff;
    color: black;
}
.verification-brand {
    display: flex;
    align-items: center;
    padding: 70px;
    background: #FFF5E7;
    color: rgb(128, 0, 73);
}

.brand-content {
    max-width: 480px;
}

.brand-label,
.mobile-brand {
    font-size: 12px;
    font-weight: bold;
    letter-spacing: 3px;
}

.brand-content h1 {
    font-size: clamp(36px, 4vw, 58px);
    line-height: 1.12;
    margin: 30px 0 20px;
}

.brand-content p {
    color: black;
    font-size: 17px;
    line-height: 1.7;
}

.brand-content img {
    width: 100px;
    height: auto;
    display: block;
    margin: 20px auto 0;
    transform-origin: top center;
    animation: hangingSwing 3s ease-in-out infinite;
}
.verification-section {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 40px 24px;
}

.verification-card {
    width: 100%;
    max-width: 430px;
}

.verification-card h2 {
    font-size: 30px;
    margin: 0 0 15px;
}

.email-icon {
    width: 65px;
    height: 65px;
    border-radius: 50%;
    background: #FFF5E7;
    color: rgb(128, 0, 73);
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 28px;
    margin-bottom: 25px;
}

.subtitle {
    color: #777;
    line-height: 1.7;
    margin-bottom: 20px;
}

.instruction {
    color: #777;
    font-size: 14px;
    line-height: 1.6;
    margin-bottom: 25px;
}
.success-message {
    color: #27834A;
    background: #EFF9F1;
    padding: 12px;
    border-radius: 7px;
    font-size: 13px;
    line-height: 1.5;
    margin-bottom: 20px;
}
.submit-button,
.logout-button {
    width: 100%;
    padding: 15px;
    margin-top: 10px;
    border: none;
    border-radius: 7px;
    font-weight: bold;
    font-size: 15px;
    cursor: pointer;
    transition: background 0.2s ease;
}

.submit-button {
    background: #FEF0E3;
    color: black;
}

.submit-button:hover {
    background: #eed4b9;
}

.logout-button {
    background: transparent;
    border: 1px solid #dedce8;
    color: rgb(128, 0, 73);
}

.logout-button:hover {
    background: #FFF5E7;
}

.footer-text {
    margin-top: 25px;
    text-align: center;
    color: #999;
    font-size: 12px;
}
.mobile-brand {
    display: none;
    color: black;
    margin-bottom: 35px;
}

.mobile-brand img {
    width: 55px;
    height: auto;
    display: block;
    margin-bottom: 10px;
    transform-origin: top center;
    animation: hangingSwing 3s ease-in-out infinite;
}

@keyframes hangingSwing {
    0% {
        transform: rotate(-17deg);
    }

    50% {
        transform: rotate(17deg);
    }

    100% {
        transform: rotate(-17deg);
    }
}
@media (max-width: 800px) {
    .verification-page {
        grid-template-columns: 1fr;
    }

    .verification-brand {
        display: none;
    }

    .mobile-brand {
        display: block;
    }
}
</style>
