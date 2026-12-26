---
title: "Development Plans"
date: 2024-01-01
draft: false
language: en
description: "Development plans for Tech Force LLC — AI-handled dev requests with staging review and your approval before anything goes live. Plans start at $50 a month."
---

<div class="not-prose max-w-4xl mx-auto">

<p class="text-lg text-gray-600 dark:text-gray-300 mb-8 leading-relaxed">
  Build and change your app with AI, and get a senior engineer when you get stuck.
  Plans start at $50 a month.
</p>

<div class="mb-12 p-8 bg-gray-50 dark:bg-gray-900 rounded-2xl border border-gray-100 dark:border-gray-700">
  <h2 class="text-2xl font-black text-gray-900 dark:text-white mb-4">How it works</h2>
  <ol class="space-y-3 text-gray-600 dark:text-gray-300 leading-relaxed">
    <li>Send a dev request by email.</li>
    <li>An AI agent makes the change on your staging site.</li>
    <li>You check it there and approve it.</li>
    <li>Only then does it go live.</li>
  </ol>
</div>

<!-- DIY -->
<div class="mb-12 p-8 bg-gray-50 dark:bg-gray-900 rounded-2xl border border-gray-100 dark:border-gray-700">
  <h2 class="text-2xl font-black text-gray-900 dark:text-white mb-2">DIY</h2>
  <p class="font-bold text-primary-600 dark:text-primary-400 mb-4">$50 / month</p>
  <ul class="space-y-2 text-gray-600 dark:text-gray-300 text-sm">
    <li>· AI-handled dev requests within your plan's usage limit</li>
    <li>· Staging review of every change</li>
    <li>· Your approval before anything goes to production</li>
  </ul>
  <p class="text-gray-600 dark:text-gray-300 mt-3 text-sm">
    No hands-on help included. If you get stuck, upgrade to Assisted or book billable hours.
  </p>
</div>

<!-- Assisted -->
<div class="mb-12 p-8 bg-gray-50 dark:bg-gray-900 rounded-2xl border border-gray-100 dark:border-gray-700">
  <h2 class="text-2xl font-black text-gray-900 dark:text-white mb-2">Assisted</h2>
  <p class="font-bold text-primary-600 dark:text-primary-400 mb-4">$100 / month</p>
  <p class="text-gray-600 dark:text-gray-300 mb-4 leading-relaxed">
    Everything in DIY, plus hands-on help from Jacob when a request gets stuck or needs senior judgment.
  </p>
  <p class="text-gray-600 dark:text-gray-300 text-sm">
    Help beyond the plan is $150/hour, billed only after you approve it.
  </p>
</div>

<!-- Both plans -->
<div class="mb-12 p-8 bg-gray-50 dark:bg-gray-900 rounded-2xl border border-gray-100 dark:border-gray-700">
  <h2 class="text-2xl font-black text-gray-900 dark:text-white mb-4">Both plans</h2>
  <p class="text-gray-600 dark:text-gray-300 leading-relaxed">
    Usage limits apply. For your first 90 days there are no overage charges while we track your usage.
    After that, we'll agree on what's included and what extra usage costs before you're charged for any.
    Every project gets a review before work starts. New features and larger or more complex projects are
    quoted separately.
  </p>
</div>

<!-- Signup form -->
<div class="mt-12 p-8 bg-gray-50 dark:bg-gray-900 rounded-2xl border border-gray-100 dark:border-gray-700">
  <h2 class="text-2xl font-black text-gray-900 dark:text-white mb-2">Get Started</h2>
  <p class="text-gray-600 dark:text-gray-300 mb-6">Tell us about your app and what you'd like to change.</p>

  <form id="plan-signup" name="plan-signup" class="space-y-6">
    <div>
      <label for="name" class="block mb-2 font-semibold text-gray-900 dark:text-gray-200 text-sm">Your Name</label>
      <input type="text" name="name" id="name" required
        class="shadow-sm bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-primary-500 focus:border-primary-500 block w-full p-3 dark:bg-gray-700 dark:border-gray-600 dark:placeholder-gray-400 dark:text-white"
        placeholder="Jane Smith">
    </div>
    <div>
      <label for="email" class="block mb-2 font-semibold text-gray-900 dark:text-gray-200 text-sm">Your Email</label>
      <input type="email" name="email" id="email" required
        class="shadow-sm bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-primary-500 focus:border-primary-500 block w-full p-3 dark:bg-gray-700 dark:border-gray-600 dark:placeholder-gray-400 dark:text-white"
        placeholder="jane@company.com">
    </div>
    <div>
      <label for="business" class="block mb-2 font-semibold text-gray-900 dark:text-gray-200 text-sm">Business</label>
      <input type="text" name="business" id="business"
        class="shadow-sm bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-primary-500 focus:border-primary-500 block w-full p-3 dark:bg-gray-700 dark:border-gray-600 dark:placeholder-gray-400 dark:text-white"
        placeholder="Acme Inc.">
    </div>
    <div>
      <label for="app_url" class="block mb-2 font-semibold text-gray-900 dark:text-gray-200 text-sm">App URL (optional)</label>
      <input type="url" name="app_url" id="app_url"
        class="shadow-sm bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-primary-500 focus:border-primary-500 block w-full p-3 dark:bg-gray-700 dark:border-gray-600 dark:placeholder-gray-400 dark:text-white"
        placeholder="https://yourapp.com">
    </div>
    <div>
      <label for="plan" class="block mb-2 font-semibold text-gray-900 dark:text-gray-200 text-sm">Plan</label>
      <select name="plan" id="plan" required
        class="shadow-sm bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-primary-500 focus:border-primary-500 block w-full p-3 dark:bg-gray-700 dark:border-gray-600 dark:text-white">
        <option value="DIY ($50/month)">DIY — $50/month</option>
        <option value="Assisted ($100/month)">Assisted — $100/month</option>
        <option value="Not sure yet">Not sure yet</option>
      </select>
    </div>
    <div>
      <label for="details" class="block mb-2 font-semibold text-gray-900 dark:text-gray-200 text-sm">What does your app do, and what do you want help with?</label>
      <textarea id="details" name="details" rows="5" required
        class="block p-3 w-full text-sm text-gray-900 bg-gray-50 rounded-lg shadow-sm border border-gray-300 focus:ring-primary-500 focus:border-primary-500 dark:bg-gray-700 dark:border-gray-600 dark:placeholder-gray-400 dark:text-white"
        placeholder="Tell us about your app and what you'd like to build or change."></textarea>
    </div>
    <div class="h-0 overflow-hidden m-0 absolute">
      <input type="text" id="first-name" name="first_name" class="h-0">
    </div>
    <div class="flex items-center gap-4">
      <button type="submit"
        class="px-8 py-3 font-bold text-white btn-primary rounded-lg hover:opacity-90 transition-colors">
        Get Started
      </button>
      <div id="spinner" class="hidden animate-spin rounded-full h-8 w-8 border-primary-500 border-4 border-dotted"></div>
    </div>
    <p class="text-sm text-gray-500 dark:text-gray-400">
      No payment is taken here. We'll confirm your plan and send an invoice.
    </p>
    <p id="form-submitted" class="hidden text-green-600 dark:text-green-400 font-semibold">
      Thanks, we got your signup. We'll email you to confirm your plan and next steps.
    </p>
    <p id="form-error" class="hidden text-red-600 dark:text-red-400">
      Something went wrong. Please email us directly at jmstewart1127@gmail.com.
    </p>
  </form>
</div>

</div>

<script>
  const form = document.querySelector('#plan-signup');
  form.addEventListener('submit', async function(event) {
    event.preventDefault();

    const submitButton = form.querySelector('button[type="submit"]');
    submitButton.disabled = true;
    form.querySelector('#form-error').classList.add('hidden');
    form.querySelector('#spinner').classList.remove('hidden');

    const formInputs = this.elements;
    if (formInputs['first_name'].value.length) { // honeypot: silently drop bots
      submitButton.disabled = false;
      form.querySelector('#spinner').classList.add('hidden');
      return;
    }

    const formData = new FormData();
    formData.append('name', formInputs['name'].value);
    formData.append('email', formInputs['email'].value);
    formData.append('business', formInputs['business'].value);
    formData.append('app_url', formInputs['app_url'].value);
    formData.append('plan', formInputs['plan'].value);
    formData.append('details', formInputs['details'].value);

    try {
      const response = await fetch('https://formsubmit.co/ajax/11f21c5315b410833d7fac875d9824c3', {
        method: 'POST',
        body: formData
      });

      let success = false;
      try {
        const data = await response.json();
        if (data && (data.success === true || data.success === 'true')) success = true;
      } catch (e) {
        success = false;
      }

      if (!success) {
        form.querySelector('#form-error').classList.remove('hidden');
        return;
      }

      form.querySelector('#form-submitted').classList.remove('hidden');
      form.reset();
    } catch (e) {
      form.querySelector('#form-error').classList.remove('hidden');
    } finally {
      submitButton.disabled = false;
      form.querySelector('#spinner').classList.add('hidden');
    }
  });
</script>
