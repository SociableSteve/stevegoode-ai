import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';
import { readFileSync } from 'node:fs';
import { getSite } from '../src/site';

const config: { domain: string } = JSON.parse(
  readFileSync(new URL('../site.json', import.meta.url), 'utf8').replace(
    /^\uFEFF/,
    '',
  ),
);
const site = getSite(config.domain);

async function checkPage(page: import('@playwright/test').Page, path: string) {
  await expect(page.locator('link[rel="canonical"]')).toHaveAttribute(
    'href',
    site.url + path,
  );
  await expect(page.locator('meta[name="robots"]')).toHaveAttribute(
    'content',
    'noindex, nofollow',
  );
  expect(
    await page.evaluate(
      () => document.documentElement.scrollWidth <= window.innerWidth,
    ),
  ).toBe(true);
  expect((await new AxeBuilder({ page }).analyze()).violations).toEqual([]);
}

test('the reader can move from systemic thinking through guidance to a working tool', async ({
  page,
}) => {
  await page.goto('/');
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(
    'Making AI effective in engineering organisations.',
  );
  await expect(
    page.locator('a[href="https://stevegoode.engineer/"]'),
  ).toBeVisible();
  await checkPage(page, '/');
  await page
    .getByRole('link', { name: 'AI adoption is not the outcome', exact: true })
    .click();
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(
    'AI adoption is not the outcome',
  );
  await checkPage(page, '/thinking/adoption-is-not-the-outcome/');
  await page.getByRole('link', { name: 'Apply this thinking' }).click();
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(
    'Introducing AI into an existing engineering organisation',
  );
  await checkPage(page, '/guidance/introducing-ai/');
  await page.getByRole('link', { name: 'Explore your own evidence' }).click();
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(
    'AI workflow effort comparator',
  );
  await checkPage(page, '/tools/workflow-effort/');
  await page.locator('#baseline-work').fill('40');
  await page.locator('#baseline-review').fill('20');
  await page.locator('#assisted-work').fill('30');
  await page.locator('#assisted-review').fill('20');
  await page.getByRole('button', { name: 'Calculate' }).click();
  await expect(page.getByRole('status')).toHaveText(
    'Baseline: 60 min. AI-assisted: 50 min. The assisted workflow required 10 min less effort.',
  );
  await page.getByRole('button', { name: 'Clear' }).click();
  await expect(page.getByRole('status')).toContainText(
    'Enter your observations',
  );
  await page.getByRole('link', { name: 'Return to the guidance' }).click();
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(
    'Introducing AI into an existing engineering organisation',
  );
});

test('decimal totals that display equally report the same effort in either order', async ({
  page,
}) => {
  await page.goto('/tools/workflow-effort/');
  for (const values of [
    ['0.1', '0.2', '0.3', '0'],
    ['0.3', '0', '0.1', '0.2'],
  ]) {
    for (const [index, id] of [
      'baseline-work',
      'baseline-review',
      'assisted-work',
      'assisted-review',
    ].entries()) {
      await page.locator(`#${id}`).fill(values[index]);
    }
    await page.getByRole('button', { name: 'Calculate' }).click();
    await expect(page.getByRole('status')).toContainText(
      'The assisted workflow required the same effort.',
    );
  }
});

test('supporting resource remains accessible without leading the homepage', async ({
  page,
}) => {
  await page.goto('/');
  await page
    .getByRole('link', { name: 'AI workflow experiment planner', exact: true })
    .click();
  await expect(page.getByRole('heading', { level: 1 })).toHaveText(
    'AI workflow experiment planner',
  );
  await checkPage(page, '/resources/experiment-planner/');
  await page.getByRole('link', { name: 'Return to the guidance' }).click();
  await expect(page).toHaveURL(/\/guidance\/introducing-ai\/$/);
});

test('topic navigation presents only existing reading destinations', async ({
  page,
}) => {
  await page.goto('/');
  await expect(
    page
      .locator('#start-here')
      .getByRole('link', { name: 'Read the perspective' }),
  ).toHaveAttribute('href', '/thinking/adoption-is-not-the-outcome/');
  await page.getByRole('link', { name: 'Topics', exact: true }).click();
  await expect(page).toHaveURL(/\/#topics$/);
  const topics = page.locator('#topics');
  await expect(topics.getByRole('link')).toHaveCount(2);
  await expect(
    topics.getByRole('link', { name: 'Introducing AI into engineering' }),
  ).toHaveAttribute('href', '/guidance/introducing-ai/');
  await expect(
    topics.getByRole('link', { name: 'Measuring AI effectiveness' }),
  ).toHaveAttribute('href', '/thinking/adoption-is-not-the-outcome/');
  await expect(topics.getByText('Planned', { exact: true })).toHaveCount(2);
  await page.getByRole('link', { name: 'Contributions', exact: true }).click();
  await expect(page).toHaveURL(/\/#contributions$/);
});

test('appearance can be changed and persists across navigation', async ({
  page,
}) => {
  await page.goto('/');
  const appearance = page.getByLabel('Appearance');
  await appearance.selectOption('dark');
  await expect(page.locator('.sg-theme')).toHaveAttribute(
    'data-appearance',
    'dark',
  );
  await page.getByRole('link', { name: 'Read the perspective' }).click();
  await expect(page.locator('.sg-theme')).toHaveAttribute(
    'data-appearance',
    'dark',
  );
  await expect(page.getByLabel('Appearance')).toHaveValue('dark');
  await page.getByLabel('Appearance').selectOption('light');
  await expect(page.locator('.sg-theme')).toHaveAttribute(
    'data-appearance',
    'light',
  );
  await page.getByLabel('Appearance').selectOption('system');
  await expect(page.locator('.sg-theme')).toHaveAttribute(
    'data-appearance',
    'system',
  );
});
