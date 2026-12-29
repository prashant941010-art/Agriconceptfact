# TARGET WITH SAH — Online Mock Test Portal

यह पैकेज नए Supabase प्रोजेक्ट (`hzajgkownzdenazlrkfw`) और Admin Email (`prashant941010@gmail.com`) के साथ तैयार है।

## शामिल फाइलें
- `index.html` — मुख्य मॉक टेस्ट पोर्टल (auto cache-buster और नए Supabase प्रोजेक्ट से जुड़ा हुआ)।
- `vercel.json` — HTML के लिए `no-store` कैश हेडर ताकि मोबाइल पर पुराना पोर्टल कैश न रहे।
- `supabase_missing_tables_and_rpc.sql` — 3 बाकी टेबल्स (`mock_test_questions`, `mock_test_student_private`, `mock_test_results`) और `submit_mock_test_result` RPC।

## स्टेप 1: Supabase में बाकी SQL चलाएँ
Supabase Dashboard → **SQL Editor** में जाकर `supabase_missing_tables_and_rpc.sql` का पूरा कोड पेस्ट करें और **Run** दबाएँ।

## स्टेप 2: Supabase Auth (Admin Email) सेटअप
1. **Authentication → Users → Add User → Create new user** में `prashant941010@gmail.com` जोड़ें (Auto Confirm User चालू रखें)।
2. **Authentication → URL Configuration**:
   - **Site URL**: `https://targetwithsahonlinemocktestportal.vercel.app`
   - **Redirect URLs**: `https://targetwithsahonlinemocktestportal.vercel.app/**` और अपना नया Vercel URL (अगर अलग हो)।
3. **Authentication → Providers → Email**: Email Login / OTP चालू रखें।

## स्टेप 3: GitHub और Vercel पर अपलोड
1. GitHub repository में `index.html`, `vercel.json`, `README.md` अपलोड करें (`supabase_missing_tables_and_rpc.sql` चाहें तो बैकअप के लिए रख सकते हैं)।
2. Vercel अपने आप GitHub से redeploy कर देगा।
