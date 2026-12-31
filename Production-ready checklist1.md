# Web Software Development Checklist

এই README ফাইলটি একটি website, web service বা web software তৈরি করার সময় ব্যবহার করার জন্য। প্রতিটি project শুরু করার আগে এবং launch করার আগে checklist ধরে যাচাই করতে হবে, যাতে গুরুত্বপূর্ণ কোনো বিষয় বাদ না পড়ে।

> সব project-এ সব feature লাগবে না। যেগুলো প্রযোজ্য নয়, সেগুলোতে `N/A` লিখে রাখতে হবে।

---

## 1. Project Definition

- [ ] Project-এর নাম ঠিক করা
- [ ] Project-এর উদ্দেশ্য এক বাক্যে লেখা
- [ ] Target user কারা, তা নির্ধারণ করা
- [ ] User কোন সমস্যার সমাধান পাবে, তা লেখা
- [ ] Website, web application, API service, নাকি SaaS, তা ঠিক করা
- [ ] Main feature-এর তালিকা তৈরি করা
- [ ] কোন feature এখন হবে না, তা আলাদা করে লেখা
- [ ] User role নির্ধারণ করা: visitor, customer, admin, staff, super admin
- [ ] Success metric ঠিক করা: order, booking, signup, lead, payment ইত্যাদি

## 2. Requirement ও Planning

- [ ] প্রতিটি page-এর তালিকা তৈরি করা
- [ ] প্রতিটি user flow লেখা: signup, login, order, payment, booking ইত্যাদি
- [ ] Form-এর field ও validation rule ঠিক করা
- [ ] Business rule লেখা: price, discount, delivery charge, cancellation, refund
- [ ] Email, SMS, WhatsApp বা push notification লাগবে কিনা ঠিক করা
- [ ] Payment gateway লাগবে কিনা ঠিক করা
- [ ] File বা image upload লাগবে কিনা ঠিক করা
- [ ] Multi-language লাগবে কিনা ঠিক করা
- [ ] Third-party API-এর তালিকা তৈরি করা
- [ ] Timeline ও priority ঠিক করা: must-have, should-have, later

## 3. System Architecture

- [ ] Frontend technology নির্বাচন করা
- [ ] Backend technology নির্বাচন করা
- [ ] Database নির্বাচন করা
- [ ] Monolith নাকি microservice, তা সিদ্ধান্ত নেওয়া
- [ ] REST API নাকি GraphQL, তা ঠিক করা
- [ ] Authentication পদ্ধতি ঠিক করা: session, JWT, OAuth ইত্যাদি
- [ ] File storage ঠিক করা: local, S3-compatible storage, Cloudinary ইত্যাদি
- [ ] Cache দরকার কিনা ঠিক করা: Redis
- [ ] Background job দরকার কিনা ঠিক করা: queue, worker, cron
- [ ] Environment আলাদা করা: development, staging, production
- [ ] Architecture diagram তৈরি করা

## 4. UI / UX

- [ ] Brand color, font ও logo ঠিক করা
- [ ] Mobile-first responsive design করা
- [ ] Desktop, tablet ও mobile layout পরীক্ষা করা
- [ ] Navigation সহজ ও পরিষ্কার রাখা
- [ ] প্রতিটি page-এর main action বা CTA পরিষ্কার রাখা
- [ ] Loading state রাখা
- [ ] Empty state রাখা
- [ ] Error state রাখা
- [ ] Success message রাখা
- [ ] Form validation message user-friendly করা
- [ ] Button, link ও form-এর hover/focus state রাখা
- [ ] Accessibility যাচাই করা: contrast, keyboard navigation, alt text, label

## 5. Frontend Development

- [ ] Reusable component তৈরি করা
- [ ] Routing ঠিকভাবে সাজানো
- [ ] API call-এর জন্য আলাদা service layer রাখা
- [ ] Global state দরকার হলে ঠিকভাবে manage করা
- [ ] Form validation frontend ও backend দুই জায়গাতেই রাখা
- [ ] Image optimize করা
- [ ] Lazy loading ব্যবহার করা যেখানে দরকার
- [ ] Broken link পরীক্ষা করা
- [ ] 404 page তৈরি করা
- [ ] 500 বা general error page তৈরি করা
- [ ] Browser compatibility পরীক্ষা করা

## 6. Backend ও API

- [ ] API endpoint-এর তালিকা তৈরি করা
- [ ] Request ও response format ঠিক করা
- [ ] Proper HTTP status code ব্যবহার করা
- [ ] Input validation করা
- [ ] Error handling centralized করা
- [ ] Pagination রাখা যেখানে list বড় হতে পারে
- [ ] Search, filter ও sorting রাখা যেখানে দরকার
- [ ] Rate limiting রাখা
- [ ] API versioning নিয়ে সিদ্ধান্ত নেওয়া
- [ ] API documentation তৈরি করা
- [ ] Sensitive data response-এ পাঠানো হচ্ছে কিনা যাচাই করা

## 7. Database

- [ ] Database schema design করা
- [ ] Table/collection ও relationship ঠিক করা
- [ ] Primary key ও foreign key ঠিক করা
- [ ] Unique constraint রাখা যেখানে দরকার
- [ ] Index তৈরি করা গুরুত্বপূর্ণ query-এর জন্য
- [ ] Migration ব্যবহার করা
- [ ] Seed data তৈরি করা
- [ ] Soft delete লাগবে কিনা ঠিক করা
- [ ] Created at ও updated at রাখা
- [ ] Backup system রাখা
- [ ] Restore test করা

## 8. Authentication ও Authorization

- [ ] Signup system রাখা
- [ ] Login system রাখা
- [ ] Logout system রাখা
- [ ] Password hash করে রাখা, কখনো plain text নয়
- [ ] Forgot password ও reset password রাখা
- [ ] Email verification লাগবে কিনা ঠিক করা
- [ ] Role-based access control রাখা
- [ ] Admin route সুরক্ষিত করা
- [ ] User নিজের data ছাড়া অন্যের data দেখতে পারছে কিনা পরীক্ষা করা
- [ ] Session/token expiry ঠিক করা
- [ ] Brute-force login protection রাখা

## 9. Admin Panel

- [ ] Admin login রাখা
- [ ] Dashboard-এ গুরুত্বপূর্ণ summary রাখা
- [ ] User management রাখা
- [ ] Content/product/order management রাখা
- [ ] Search ও filter রাখা
- [ ] Status change করার ব্যবস্থা রাখা
- [ ] Report বা export দরকার কিনা ঠিক করা
- [ ] Admin activity log রাখা
- [ ] Delete করার আগে confirmation রাখা

## 10. Security

- [ ] HTTPS ব্যবহার করা
- [ ] Environment variable-এ secret রাখা
- [ ] `.env` file Git-এ commit না করা
- [ ] SQL injection প্রতিরোধ করা
- [ ] XSS প্রতিরোধ করা
- [ ] CSRF protection রাখা যেখানে প্রযোজ্য
- [ ] CORS ঠিকভাবে configure করা
- [ ] File upload-এর type ও size validation করা
- [ ] Password ও API key log-এ না লেখা
- [ ] Dependency vulnerability পরীক্ষা করা
- [ ] Security header ব্যবহার করা
- [ ] Admin ও database access সীমিত রাখা
- [ ] Regular backup রাখা

## 11. SEO ও Discoverability

Website তৈরি করলেই Google-এ দেখা যাবে, এমন নয়। Launch-এর পর search engine ও AI tool যাতে website খুঁজে পায়, তার জন্য নিচের কাজগুলো করতে হবে।

- [ ] প্রতিটি page-এর unique title রাখা
- [ ] প্রতিটি page-এর meta description রাখা
- [ ] Proper heading structure রাখা: H1, H2, H3
- [ ] Clean ও readable URL ব্যবহার করা
- [ ] Image-এর alt text রাখা
- [ ] Canonical URL রাখা যেখানে দরকার
- [ ] `robots.txt` তৈরি করা
- [ ] XML sitemap তৈরি করা
- [ ] Sitemap Google Search Console-এ submit করা
- [ ] Google Search Console-এ website add ও verify করা
- [ ] Google কোন keyword থেকে visitor পাঠাচ্ছে, তা monitor করা
- [ ] Bing Webmaster Tools-এ website add করা
- [ ] Open Graph tags রাখা: `og:title`, `og:description`, `og:image`, `og:url`
- [ ] Twitter/X card tags রাখা
- [ ] Social share preview WhatsApp, Facebook ও LinkedIn-এ পরীক্ষা করা
- [ ] Structured data/schema markup রাখা যেখানে প্রযোজ্য
- [ ] `llms.txt` file রাখার কথা বিবেচনা করা, যাতে AI tool website-এর উদ্দেশ্য ও গুরুত্বপূর্ণ page সহজে বুঝতে পারে
- [ ] Broken link ও indexing error নিয়মিত পরীক্ষা করা

> `llms.txt` এখনো নতুন ধারণা। এটি রাখলে AI tool-এর জন্য website বোঝা সহজ হতে পারে, কিন্তু এটি কোনো ranking বা AI visibility-এর guarantee নয়।

## 12. Performance

- [ ] Page load speed পরীক্ষা করা
- [ ] Image compress ও resize করা
- [ ] CSS ও JavaScript bundle size পরীক্ষা করা
- [ ] অপ্রয়োজনীয় library বাদ দেওয়া
- [ ] Browser cache configure করা
- [ ] CDN ব্যবহারের কথা বিবেচনা করা
- [ ] Database query optimize করা
- [ ] N+1 query সমস্যা আছে কিনা পরীক্ষা করা
- [ ] Redis cache ব্যবহার করা যেখানে সত্যিই দরকার
- [ ] Core Web Vitals পরীক্ষা করা

## 13. Payment ও Order System

যদি project-এ payment বা order থাকে:

- [ ] Product/service price server থেকে verify করা
- [ ] Cart calculation backend-এ যাচাই করা
- [ ] Delivery charge rule ঠিক করা
- [ ] Coupon/discount rule ঠিক করা
- [ ] Payment gateway integration করা
- [ ] Payment success, failure ও cancel flow তৈরি করা
- [ ] Webhook verify করা
- [ ] Duplicate payment/order প্রতিরোধ করা
- [ ] Invoice তৈরি করা
- [ ] Order status tracking রাখা
- [ ] Refund ও cancellation process ঠিক করা
- [ ] Courier integration লাগলে order create, tracking ID, COD ও status update-এর flow ঠিক করা

## 14. Notification ও Communication

- [ ] Contact form রাখা
- [ ] Form submit হলে admin notification পাঠানো
- [ ] User confirmation email পাঠানো
- [ ] Order/booking status notification পাঠানো
- [ ] Password reset email পাঠানো
- [ ] Spam protection রাখা: captcha বা honeypot
- [ ] Email template তৈরি করা
- [ ] WhatsApp বা phone contact সহজে খুঁজে পাওয়া যায় কিনা যাচাই করা

## 15. Testing

- [ ] Main user flow manually test করা
- [ ] Signup ও login test করা
- [ ] Form validation test করা
- [ ] Admin panel test করা
- [ ] Payment flow test করা
- [ ] Mobile ও desktop test করা
- [ ] Different browser test করা
- [ ] API error response test করা
- [ ] Permission ও role test করা
- [ ] File upload test করা
- [ ] Unit test লেখা গুরুত্বপূর্ণ logic-এর জন্য
- [ ] Integration test লেখা গুরুত্বপূর্ণ API-এর জন্য
- [ ] End-to-end test বিবেচনা করা
- [ ] Production-এ যাওয়ার আগে staging-এ test করা

## 16. Deployment

- [ ] Domain ঠিক করা
- [ ] DNS configure করা
- [ ] SSL certificate চালু করা
- [ ] Production environment variable সেট করা
- [ ] Database migration production-এ চালানো
- [ ] Build process ঠিক করা
- [ ] Docker ব্যবহার করলে Dockerfile ও compose file ঠিক করা
- [ ] CI/CD pipeline তৈরি করা
- [ ] Server log দেখার ব্যবস্থা রাখা
- [ ] Rollback plan রাখা
- [ ] Deployment-এর পর main page ও login test করা

## 17. Monitoring ও Maintenance

- [ ] Uptime monitoring রাখা
- [ ] Error tracking রাখা
- [ ] Server resource monitor করা
- [ ] Database backup নিয়মিত হচ্ছে কিনা যাচাই করা
- [ ] Log review করা
- [ ] Dependency update করা
- [ ] Security update দেওয়া
- [ ] Broken link পরীক্ষা করা
- [ ] Google Search Console-এর error পরীক্ষা করা
- [ ] Analytics দেখে user behaviour বোঝা
- [ ] User feedback সংগ্রহ করা

## 18. Documentation

- [ ] README-তে project পরিচিতি লেখা
- [ ] Installation instruction লেখা
- [ ] Environment variable-এর তালিকা লেখা, secret value ছাড়া
- [ ] Local development চালানোর command লেখা
- [ ] Database setup instruction লেখা
- [ ] Deployment instruction লেখা
- [ ] API documentation রাখা
- [ ] Admin user guide তৈরি করা
- [ ] Known issue ও future plan লেখা

## 19. Legal ও Trust

- [ ] Privacy Policy page রাখা
- [ ] Terms and Conditions page রাখা
- [ ] Refund/Return Policy রাখা যেখানে প্রযোজ্য
- [ ] Contact information পরিষ্কার রাখা
- [ ] Business name ও address রাখা যেখানে প্রযোজ্য
- [ ] Copyright notice রাখা
- [ ] User data সংগ্রহ করলে তার উদ্দেশ্য জানানো

## 20. Final Launch Checklist

Launch করার আগে শেষবার যাচাই করতে হবে:

- [ ] সব main feature কাজ করছে
- [ ] Mobile-এ website ঠিকভাবে দেখা যাচ্ছে
- [ ] Login, signup ও password reset কাজ করছে
- [ ] Admin panel নিরাপদ
- [ ] Form submit হচ্ছে
- [ ] Payment/order flow কাজ করছে
- [ ] Email notification যাচ্ছে
- [ ] HTTPS চালু আছে
- [ ] Sitemap তৈরি আছে
- [ ] Google Search Console-এ website add করা হয়েছে
- [ ] Bing Webmaster Tools-এ website add করা হয়েছে
- [ ] Open Graph preview ঠিক আছে
- [ ] Analytics চালু আছে
- [ ] Backup চালু আছে
- [ ] Error page ঠিক আছে
- [ ] Privacy Policy ও Terms page আছে
- [ ] Production-এ test data সরানো হয়েছে
- [ ] Default password পরিবর্তন করা হয়েছে

---

## ভিডিও থেকে নেওয়া ৫টি গুরুত্বপূর্ণ পয়েন্ট

1. **Google Search Console:** Website add করতে হবে, যাতে Google জানতে পারে website আছে এবং কোন keyword থেকে visitor আসছে তা দেখা যায়।
2. **Sitemap:** এটি website-এর মানচিত্র। এর মাধ্যমে Google সব page দ্রুত খুঁজে index করতে পারে।
3. **LLMS.txt:** AI tool যাতে website-এর বিষয়বস্তু সহজে বুঝতে পারে, তার জন্য এই file রাখার কথা বলা হয়েছে।
4. **Open Graph Tags:** WhatsApp, Facebook বা LinkedIn-এ link share করলে title, description ও image সহ proper preview দেখানোর জন্য দরকার।
5. **Bing Webmaster Tools:** শুধু Google নয়, Bing-এও website add করা উচিত, কারণ বিভিন্ন search ও AI service Bing-এর data ব্যবহার করতে পারে।

## Prompt Word For UI:
1. **Glassmorphism** — ঝাপসা কাচের মতো effect
2. **Claymorphism** — মাটির তৈরি জিনিসের মতো নরম 3D look
3. **Neumorphism** — নরম, হালকা উঁচু button-এর মতো design
4. **Brutalism** — বড়, কাঁচা আর bold text-ভিত্তিক design
5. **Bento Grid** — বাক্স বাক্স করে সাজানো layout
6. **Skeuomorphism** — আসল বস্তুর মতো দেখতে design
7. **Liquid Glass** — Apple-এর 2025 সালের glass look
8. **Spatial UI** — বাতাসে ভাসমান panel-এর মতো interface
