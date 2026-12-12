# Chapter 065 - Localize Applications and Support Accessibility

Localization adapts content and formats to a user's language and region. Accessibility makes an application usable by people with different abilities and input methods. Both are part of building a reliable interface for a broad audience.

Plan these needs early. Retrofitting every date, message, form, and interaction can be more difficult than designing the page to support them from the beginning.

## Separate language from formatting

Localization provides translated text. Globalization makes the application handle different cultures and formats, such as dates, numbers, currencies, and sorting.

The same date value can be displayed differently by culture. Store dates and numeric values in culture-neutral forms, then format them for display. Avoid hardcoding a particular date pattern or currency symbol into application logic.

## Configure supported cultures

ASP.NET Core can select a request culture from request information such as the `Accept-Language` header or a configured culture provider:

~~~csharp
using System.Globalization;
using Microsoft.AspNetCore.Localization;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddLocalization(options => options.ResourcesPath = "Resources");

var app = builder.Build();
var supportedCultures = new[]
{
    new CultureInfo("en-US"),
    new CultureInfo("fr-FR")
};

var localizationOptions = new RequestLocalizationOptions
{
    DefaultRequestCulture = new RequestCulture("en-US"),
    SupportedCultures = supportedCultures,
    SupportedUICultures = supportedCultures
};
app.UseRequestLocalization(localizationOptions);
app.MapControllers();
app.Run();
~~~

Place request localization middleware before endpoints that need the selected culture. The supported culture list should match the languages the application actually provides. Do not accept arbitrary culture names without a defined product decision.

## Use resource strings

For MVC or Razor Pages, resource files can store translated strings. Inject `IStringLocalizer<T>` into a service or page model:

~~~csharp
using Microsoft.Extensions.Localization;

public sealed class HomeController(IStringLocalizer<HomeController> localizer) : Controller
{
    public IActionResult Index()
    {
        ViewData["Welcome"] = localizer["WelcomeMessage"];
        return View();
    }
}
~~~

Resource files use a base name and culture suffix according to the application's resource path and type name. Keep keys meaningful and avoid building sentences by concatenating translated fragments. Word order and grammar vary between languages.

For Blazor components, inject a localizer and render resource strings. Keep resource values as text and allow Razor to encode them normally. Localization of some MVC-specific features differs from Blazor, so confirm the approach for the app's UI framework.

## Format dates, numbers, and plural text

Use culture-aware formatting:

~~~csharp
var displayedDate = course.UpdatedAt.ToString("D", CultureInfo.CurrentCulture);
var displayedPrice = price.ToString("C", CultureInfo.CurrentCulture);
~~~

Use correct date and time types. An instant should usually be stored in UTC and converted for display. A calendar date such as a birthday is not the same concept as a timestamp. Do not change stored values just to match a display format.

Pluralization and grammatical agreement require localized resource patterns or a localization library designed for plural rules. Avoid logic that only checks whether a count equals one; languages can have more plural categories.

## Set the document language

Set the correct language on the HTML document so browsers and assistive technology can interpret the text appropriately:

~~~html
<html lang="en">
~~~

For a page in another language, use the appropriate language tag. Mixed-language passages may need a `lang` attribute on the specific element. This also helps speech tools pronounce text more accurately.

## Use semantic HTML and clear structure

Accessible pages use meaningful HTML elements:

- Use headings in a logical order.
- Use `<button>` for actions and `<a>` for navigation.
- Use lists and tables for the structure they represent.
- Provide visible labels for form controls.
- Use table headers and captions for data tables.
- Keep landmarks such as `header`, `nav`, `main`, and `footer` meaningful.

Do not select an element only for its default appearance. A clickable `<div>` lacks built-in keyboard and accessibility behavior that a button provides.

## Make forms and errors accessible

Associate every input with a label. Explain errors in text and connect them to the relevant field. In a Blazor or Razor form, use field labels and validation message components. When submission fails, provide a summary or focus the user on the error in a predictable way.

Do not use color alone to show status. Include text or an icon with accessible text. Ensure focus remains visible and moves sensibly after dynamic updates.

## Support keyboard and assistive technology

Every interactive function should be reachable using a keyboard. Use native elements that support keyboard behavior. Maintain a visible focus indicator. Do not create keyboard traps, and let users escape dialogs with the expected key behavior.

Use ARIA attributes only when native HTML cannot express the needed semantics. Incorrect ARIA can make the interface less accessible. For custom widgets, follow established keyboard interaction patterns and test with assistive technology.

## Check contrast, motion, and responsive layout

Use text and control contrast that remains readable. Avoid tiny text and ensure zoom does not hide content or controls. Respect reduced-motion preferences for animations. Do not rely on hover as the only way to reveal actions.

Test layouts at different viewport widths, with increased text size, and with browser zoom. A responsive page should reflow without requiring horizontal scrolling for ordinary content, except where a data structure truly requires it.

## Test accessibility during development

Accessibility is more than an automated score. Combine:

1. Keyboard-only navigation.
2. Screen reader checks for headings, labels, and status messages.
3. Zoom and high-contrast or color-blindness checks.
4. Automated accessibility scanning as a supplementary check.
5. Feedback from people who use assistive technologies.

Test real workflows such as signing in, submitting a form, reading errors, and using a modal. Fix the underlying semantic and interaction problem rather than adding ARIA attributes only to quiet a scanner.

## Exercises with answers

1. **What is the difference between localization and globalization?**
   Answer: Localization supplies language-specific content; globalization supports culture-specific behavior and formats.

2. **Why set the HTML `lang` attribute?**
   Answer: It helps browsers and assistive technology interpret and pronounce the page's language.

3. **Should application logic concatenate translated sentence fragments?**
   Answer: No. Languages have different grammar and word order. Use complete localized resource strings.

4. **Why use a `<button>` instead of a clickable `<div>` for an action?**
   Answer: A button has native keyboard, focus, and accessibility behavior.

5. **Can color alone communicate an error?**
   Answer: No. Include text or another accessible indicator.

6. **Does automated scanning prove a page is fully accessible?**
   Answer: No. Use keyboard and assistive-technology testing too.

7. **What is a good approach to localizing a timestamp?**
   Answer: Store the instant consistently, then format it for the user's culture and time zone when displaying it.

## Solved coding challenge: localized and labeled status

Create a page that selects a supported culture, displays a localized title resource, formats a date using the current culture, and labels a status visually and textually.

~~~csharp
builder.Services.AddLocalization(options => options.ResourcesPath = "Resources");
var supported = new[] { new CultureInfo("en-US"), new CultureInfo("fr-FR") };
app.UseRequestLocalization(new RequestLocalizationOptions
{
    DefaultRequestCulture = new RequestCulture("en-US"),
    SupportedCultures = supported,
    SupportedUICultures = supported
});
~~~

~~~razor
@inject IStringLocalizer<StatusPage> Text
@using System.Globalization

<h1>@Text["PageTitle"]</h1>
<p>Updated: @Model.UpdatedAt.ToString("D", CultureInfo.CurrentCulture)</p>
<p>
    <span aria-hidden="true">●</span>
    <strong>@(Model.IsReady ? Text["Ready"] : Text["NotReady"])</strong>
</p>
~~~

Add translated resource entries for `PageTitle`, `Ready`, and `NotReady`, and set the document's `lang` value to the active UI culture. The visible words communicate the state, so the colored dot is decorative and hidden from assistive technology.

**Why this is a solution:** request culture selects resource and formatting behavior, complete strings are localized, and status is communicated with text instead of color alone.

## Chapter recap

- Localization and globalization cover both language and culture-specific behavior.
- Use resource strings and culture-aware formatting rather than hardcoded text patterns.
- Set document language and use semantic HTML.
- Make keyboard, forms, errors, focus, contrast, and motion accessible.
- Combine automated checks with keyboard and assistive-technology testing.

## Further reading

- [Official documentation](https://learn.microsoft.com/aspnet/core/) - consult the primary documentation for this chapter topic and current details.
